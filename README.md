# Advent of Code

Advent of Code that I will be doing in multiple languages for refreshment.

**Current year:** 2026 · **Languages:** Go, Python, Rust, TypeScript (Bun)

## Usage

Run a solution (once you've written it) with its input on stdin:

```bash
./run 1 go
./run 1 py
./run 1 rs
./run 1 ts
```

Create a new day from its template:

```bash
./run new 2 go    # 2026/golang/day2.go
./run new 2 py    # 2026/python/day2.py
./run new 2 rs    # 2026/rust/src/bin/day2.rs
./run new 2 ts    # 2026/typescript/day2.ts
```

`./run new` writes only a header comment containing the day title and creation
time. The title is fetched from adventofcode.com, falling back to `Day N`.

Use an example input (`YYYY/inputs/dayN_example.txt`) or another year:

```bash
./run 1 py --example
./run 2 rs --year 2025
```

Fetch your puzzle input (requires your AOC session cookie; it is read from the
environment and never written to the repo):

```bash
export AOC_SESSION=...
./run fetch 1
```

Inputs are stored as `YYYY/inputs/dayN.txt` and are ignored by git.

## Language notes

- **Go:** days are flat (`golang/dayN.go`). Use the runner or `go run dayN.go`.
  `go build ./...` will complain once there are multiple `main` functions in
  the folder.
- **Python:** standalone `dayN.py`; standard library only.
- **Rust:** Cargo project with days in `rust/src/bin/dayN.rs`.
- **TypeScript:** runs directly with Bun. After the first TypeScript day, run
  `bun install` once inside `2026/typescript` for editor types/typechecking
  (`bun run typecheck`).

`./run` prints elapsed time to stderr after each solution.
