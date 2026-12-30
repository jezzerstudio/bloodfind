# bloodfind

A tiny [fd](https://github.com/sharkdp/fd) clone written in
[Blood](https://blood-lang.org/), the pre-alpha systems language from Anomaly
(the OpenCode team). Built on 2026-12-30 against **Blood 0.0.28**, released
the same day. Blood is early pre-alpha with no backward compatibility, so
expect this code to need changes as the language moves.

## Usage

```
bloodfind [OPTIONS] [PATTERN] [PATH...]

  -e, --extension EXT   only names ending in .EXT (repeatable, dot optional)
  -t, --type f|d        only files (f) or directories (d)
  -d, --max-depth N     limit recursion depth (1 = immediate entries)
  -i, --ignore-case     case-insensitive pattern and extension
  -h, --help            this help
  -V, --version         version
```

`PATTERN` matches the file **name** (not the path): a plain pattern is a
substring match, and a pattern containing `*`, `?` or `[class]` is an
anchored glob (`*.txt`, `test_?.rs`, `[a-c]at`, `[^a-c]at`; `\*` escapes a
metacharacter). No pattern lists everything. `PATH` defaults to `.`, and a
single existing directory argument is taken as the path, so both of these
do the obvious thing:

```sh
bloodfind needle src/     # names containing "needle" under src/
bloodfind -e rs -t f      # Rust files under the current directory
bloodfind src/            # everything under src/
```

Exit code is 0 when something matched, 1 on no matches, 2 on a usage or
path error.

## Honest differences from fd

- `.git` directories are always skipped, but other hidden files **are**
  included (fd hides them by default), and there is no `.gitignore`
  support, no regex patterns, no `--exec`, no size/date filters, and no
  color output.
- Symlinks are listed (and count as files for `-t f`) but never followed.
- Results are collected and **sorted** before printing; fd streams them
  unsorted from a parallel walker. This walker is single-threaded and
  holds all matches in memory, which is fine for a mini clone and wrong
  for a huge tree.
- Matching is byte-oriented, so non-ASCII names match by bytes, and `?`
  matches one byte, not one character.
- A directory that cannot be read is reported on stderr and makes the
  exit code 2, but the walk continues elsewhere.

What it does use from Blood: typed effects (the walker declares
`needs { std.sys.Fs, std.sys.Stdio }`, the matcher is pure), unit tests
plus a `std.Tape` property test for the substring matcher, and no
`unsafe` anywhere (Blood doesn't have any).

## Build

```sh
# install Blood first: https://blood-lang.org/
blood check
blood test
blood build   # produces ./bloodfind (197 KB on Linux x86-64)
```

## Benchmark — honest numbers

Corpus: 200 directories, each with a subdirectory of 50 empty files —
10,400 entries total, warm page cache, same VM, median of 11 runs, output
to `/dev/null`. Result counts were verified identical across all three
tools for every row (fd run with `--hidden --no-ignore` to match
bloodfind's semantics).

| case | bloodfind | fd 9.0.0 (`fdfind`) | GNU find 4.9.0 |
|---|---|---|---|
| list all entries (10,400) | 12.1 ms | 21.8 ms | 14.1 ms |
| `-e txt` (3,400) | 8.2 ms | 10.8 ms | 14.5 ms |
| substring `needle` (1,000) | 7.4 ms | 11.2 ms | 14.0 ms |

Read this carefully before quoting it: at 10k entries the whole run is a
few milliseconds, so **process startup dominates** and fd's parallel
walker has nothing to amortize its thread pool against — bloodfind also
sorts its output here and still lands in the same few-ms band. This says
the binary is small and starts fast; it does **not** show bloodfind
out-walking fd on a large tree, where fd's parallelism and streaming
output are exactly what this clone lacks.

## License

MIT
