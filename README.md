# find.c

`find.c` is a small single-file C command-line tool for finding files, folders, or both using a readable query syntax. It can filter matches with name/content/size/permission/date conditions and then print results or perform actions such as copy, move, delete, or running a command per match.

The implementation lives entirely in [`main.c`](./main.c). Ruby/RSpec behavior tests live in [`spec/find_spec.rb`](./spec/find_spec.rb).

## Build

Compile with GCC:

```bash
gcc main.c -o query
```

The README uses `query` as the binary name to avoid conflicting with the system `find` command. You can choose another name if you prefer.

For development/testing, the spec suite compiles the program as `./find` with warnings enabled:

```bash
gcc -Wall -Wextra main.c -o find
```

## Usage

```bash
query <type> [shallow] [visible|hidden] [in <paths>] [where <conditions>] [then <action>]
```

If no arguments are provided, the program prints built-in help.

### Types

| Type | Matches |
|---|---|
| `files` | Regular files |
| `folders` | Directories |
| `items` | Files and directories |

### Modifiers

| Modifier | Behavior |
|---|---|
| `shallow` | Search only the specified directory; do not recurse into subdirectories |
| `visible` | Include only visible entries, and do not descend into hidden directories |
| `hidden` | Include only hidden entries; entries inside hidden directories are treated as hidden |

By default, search is recursive and includes both visible and hidden entries. `hidden` and `visible` cannot be used together.

### Paths

Use `in` to specify one or more search roots:

```bash
query files in src and docs
query folders in /tmp
```

If no path is given, the search defaults to `.`.

Path handling details:

- Paths separated by `and` are searched in order.
- `path_covered()` skips a path already covered by a previously searched path.
- After searching, `dedupe_results()` removes duplicate results by canonical path identity (using `realpath()` when possible), preserving first-seen order. This catches overlaps that simple prefix coverage can miss, such as different spellings of the same path.

### Conditions

Conditions appear after `where`. They can be negated with `not` and combined with `and`/`or`.

```bash
query files where name endswith .c and not name contains test
query files where name endswith .c or name endswith .h
```

Conditions are evaluated left-to-right with **no operator precedence**.

#### Name conditions

| Condition | Meaning |
|---|---|
| `name contains <str>` | Entry name contains substring |
| `name startswith <str>` / `name starts with <str>` | Entry name starts with substring |
| `name endswith <str>` / `name ends with <str>` | Entry name ends with substring |

Name matching is performed against the entry name (`basename`-style name), not the full path.

#### Content conditions

| Condition | Applies to | Meaning |
|---|---|---|
| `contents contains <str>` | `files` | File bytes contain the exact substring; uses byte-wise search and handles embedded NUL bytes |
| `contents similar <pct> to <file>` | `files` | File similarity is >= threshold compared to a reference file |
| `contents <pct> similar to <file>` | `files` | Alternate syntax for similarity |

Similarity notes:

- `parse_similarity()` accepts values like `98`, `98%`, `0.98`.
- Values above `1.0` are treated as percentages.
- Valid normalized ratios must be in `(0.0, 1.0]`.
- `file_similarity()` compares files byte-by-byte up to the shorter length; extra bytes in the longer file count as mismatches. Identical empty files return `1.0`.

#### Folder content/count conditions

For `folders`, `contents contains ...` can count direct/nested entries:

```bash
query folders in . where contents contains ">3" files
query folders in . where contents contains 2 files
query folders in . where contents contains ">=1" folders shallow
```

Form:

```text
contents contains <op?><n> <items|files|folders> [shallow]
```

- Operators: `>`, `>=`, `<`, `<=`, or exact numeric match when no operator is given.
- `items` counts files and folders.
- `files` counts regular files.
- `folders` counts directories.
- `shallow` counts only direct children; without it, counting recurses.
- Count visibility follows the command's `hidden`/`visible` modifier.

This form is not valid for `items` searches. For `files`, `contents contains <str>` means file-content substring search.

#### Size conditions

| Condition | Meaning |
|---|---|
| `size greaterthan <size>` / `size greater than <size>` | Entry size is greater than value |
| `size lessthan <size>` / `size less than <size>` | Entry size is less than value |

Supported size units: `b`, `kb`, `mb`, `gb`, `tb` (case-insensitive unit parsing), and plain numeric bytes. Sizes are parsed by `parse_bytes()` as binary units (`1kb == 1024`).

`byte_count()` returns file size for regular files, recursively sums regular file sizes for directories, and returns `-1` for unsupported/error cases.

#### Permission conditions

| Condition | Meaning |
|---|---|
| `perms exec` | Any execute bit is set |
| `perms is <octal>` | Permission bits exactly match the given octal mode, masked with `07777` |

Examples:

```bash
query files where perms exec
query files where perms is 644
query folders where perms is 755
```

#### Date conditions

| Condition | Meaning |
|---|---|
| `date olderthan <date>` / `date older than <date>` | `mtime` is before cutoff |
| `date newerthan <date>` / `date newer than <date>` | `mtime` is after cutoff |

Accepted date formats:

- Relative durations: `40s`, `6m`, `8h`, `1D`, `4W`, `3M`, `2Y`
- Absolute date: `MM.DD.YY`

Relative units are case-sensitive in their canonical form: `s`, `m`, `h`, `D`, `W`, `M`, `Y`. Incorrect case is rejected with a specific parse/help error. Months are approximated as 30 days and years as 365 days for relative durations.

## Actions

If no action is specified, matches are printed to stdout, one path per line.

| Action | Behavior |
|---|---|
| `then moveto <dir>` / `then move to <dir>` | Move matches into destination directory |
| `then copyto <dir>` / `then copy to <dir>` | Copy matches into destination directory |
| `then delete` | Delete matches after interactive confirmation |
| `then command <args...>` | Run a command once per match; `{file}` placeholders expand to the matched path |

### Action details

- `delete` prompts: `Delete <n> files|folders|items? [y/N]` and proceeds only on `y` or `Y`.
- `moveto`/`copyto` create the destination directory with `mkdir(dest, 0755)` if needed, tolerating existing directories.
- For destructive/tree actions (`delete`, `move`, `copy`), results are sorted parents-first with `cmp_path_len_lex()` so a directory is handled before descendants. Descendants already covered by a handled parent are skipped.
- `command` builds argv tokens from the command template, expands every `{file}` marker in each token via `expand_file_markers()`, forks, executes with `execvp()`, and waits with `waitpid()`. Non-zero/abnormal child exits cause a failure exit code.

## Code Structure (`main.c`)

`main.c` is organized into labeled sections:

### Headers and constants

Includes POSIX/Linux headers used for filesystem traversal (`dirent.h`, `sys/stat.h`), process execution (`sys/wait.h`, `unistd.h`), time (`time.h`), and general utilities. `prog_name` defaults to `"find"` and is updated from `argv[0]`.

### Core enums and data structures

- `EntryType`: `TYPE_FILES`, `TYPE_FOLDERS`, `TYPE_ITEMS`.
- `ConditionType`: name/content/size/perm/date/similarity/count conditions.
- `CompareOp`: `==`, `>`, `>=`, `<`, `<=` for folder count comparisons.
- `LogicOp`: `AND`, `OR`.
- `ActionType`: print, move, delete, copy, command.
- `ParserState`: state-machine states for CLI parsing.
- `StringArray`: dynamic array of `char*` with `count/capacity`.
- `Condition`: one parsed condition, including negation, logic op, count/similarity metadata.
- `ConditionArray`: dynamic array of `Condition`.
- `FindCommand`: fully parsed command: type, paths, conditions, action, recursion/visibility flags.

### String and array helpers

- `str_equals`, `startswith`, `endswith`, `basename`, `folder_pointer`.
- `replace()` allocates a new string with all occurrences replaced.
- `join_path()` joins directory and name with exactly one `/`, preserves root `/`, and avoids trailing-slash doubling.
- `AddString`/`FreeList` and `AddCondition`/`FreeConditions` manage dynamic arrays. Growth failures print an error and exit.

### Filesystem and I/O helpers

- `byte_count()` computes regular file size or recursive directory byte total.
- `parse_bytes()` parses numeric sizes with optional units.
- `is_executable()` and `has_permission()` check mode bits.
- `memsearch()`/`file_contains()` perform byte-aware content search.
- `parse_similarity()`, `read_file_bytes()`, `file_similarity()` implement similarity comparison.
- `copy_file_data()` copies regular file contents and preserves mode/timestamps.
- `copy_symlink()` recreates symlinks.
- `copy()`, `move()`, `delete()` implement recursive filesystem actions.
- Guards: `is_same_file()` prevents same-inode copy/move; `dest_inside_src()` prevents copying/moving a directory into itself.

### Search and evaluation

- `search()` initializes result/searched arrays, runs `search_recursive()` for each uncovered path, frees temporary state, and deduplicates results.
- `search_recursive()` walks directories with `opendir/readdir/lstat`, applies visibility rules, recursively descends when allowed, evaluates conditions left-to-right, and appends matching entries.
- `eval_condition()` implements condition semantics, including negation via `met ^ cond->negated`.
- `count_directory()` supports recursive/shallow item counting with visibility filtering.

### Action execution

`exec_action()` performs the selected action:

- `ACTION_PRINT`: print results.
- `ACTION_DELETE`: confirm, sort parents-first, skip descendants of completed parents, delete.
- `ACTION_MOVE`/`ACTION_COPY`: ensure destination exists, sort parents-first, build destination with `join_path(dest, basename(src))`, copy/move.
- `ACTION_COMMAND`: expand `{file}` in template args, fork/exec/wait per result.

### CLI parser and help

- `help(code)` prints full usage for code `0` or specific parse/validation errors for other codes.
- `main()` implements a parser state machine:
  - `STATE_TYPE` parses `files|folders|items`.
  - `STATE_MODIFIER` parses `shallow`, `visible`, `hidden`, or transitions on `in/where/then`.
  - `STATE_PATHS` collects paths until `where/then`.
  - `STATE_CONDITION` parses negation, condition keywords, values, and `and/or/then` flow.
  - `STATE_ACTION` parses action and its arguments.
- After parsing, it runs `search()`, executes the action, frees allocated memory, and returns the action exit code.

## Tests

Tests are written in RSpec under `spec/`.

Run them with:

```bash
rspec
```

The spec file compiles `main.c` to `./find` before running cases and creates a temporary fixture tree under `/tmp/ruby-test` for each example. The tests cover parsing, search behavior, visibility rules, conditions, actions, error cases, and path handling edge cases.