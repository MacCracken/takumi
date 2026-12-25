# 0003 — CLI surface and exit-code convention

- **Status**: accepted (takumi 0.8.4)
- **Date**: 2026-06-16

## Context

Through 0.8.3 `src/main.cyr` was a stub (`"takumi ready"`). All engine
capability existed but was unreachable from a shell, which also blocked the
0.9.x integration-test and CI items. 0.8.4 adds the CLI — the program's public
interface — so the command set and exit-code contract are recorded here.

Build execution (configure/make/install) is still 0.9.x, so the CLI must expose
something useful for `build` without pretending to build.

## Decision

A subcommand CLI in `src/cli.cyr`, dispatched by `main`:

| Command | Behavior |
|---|---|
| `validate <recipe.cyml>...` | parse + `validate_recipe` each; print errors/warnings |
| `list <dir>` | print `name  version` per recipe, sorted |
| `order <dir>` | print the topological build order |
| `build <dir>` | **dry-run**: validate all, resolve order, print the plan, then state execution is not yet implemented |
| `version` | print `takumi <version>` |
| `help` / `-h` / `--help` / no args | usage |

**Exit-code convention:**
- `0` — success
- `1` — operational error: bad/missing input, a recipe fails to parse or
  validate, or a dependency cycle
- `2` — usage error (unknown command, missing argument) **or** a
  not-yet-implemented path. `build` prints its plan and exits `2`, signalling
  "did not complete" without conflating it with a hard `1` failure.

**Testability split:** dispatch lives in `cli_dispatch(args_vec)` — a plain
function over a vec of cstrs that returns the exit code and never touches
`argv`. `main` only marshals `argv` into that vec. Every command is therefore
unit-tested by passing a synthetic args vec and asserting the returned code; no
subprocess harness is needed.

**Output:** plain text via direct `write` (`_putln`), not `println`, for
runtime strings — `println`'s overload dispatch routes an i64-typed argument
(which `str_cstr`/`vec_get` return) to the integer printer, which would print a
pointer instead of the string. Static string literals still use `println`.

**Version string:** a single `takumi_version()` is the CLI's version source, and
it must match `VERSION`, which `cyrius.cyml` reads. Since 1.1.7 it is in
`src/package.cyr`, the builder stamp is made from it, and a test compares it with
`VERSION`. Before that the stamp was a copy of its own, and stayed at 1.0.0.

## Consequences

- takumi is runnable; integration tests and a CI workflow can now drive it.
- `build` is honest about the 0.9.x execution gap while still doing real work
  (validation + ordering) and exercising the plan path end to end.
- The `cli_dispatch` split keeps the CLI fully covered by the in-process test
  suite (exit-code assertions) — no separate process-spawning test harness.
- Adding a command is local: a `cmd_*` function plus a `streq` branch in
  `cli_dispatch`.

## Alternatives considered

- **Flag parser (clap-style), as ark uses** — heavier than needed for a
  six-command surface; a `streq` dispatch is simpler to read and audit. Can be
  revisited if option parsing grows.
- **Omit `build` until execution lands** — rejected; a dry-run plan is useful
  now and makes the eventual execution a drop-in.
- **`build` exits `0`** — rejected; it hasn't built anything, so a non-zero
  code is the honest signal for scripts.

## Amendment (0.11.0) — `build --keep-going`

`build --execute` is fail-closed (the first package failure stops the run, exit
1) — right for CI gates. `--keep-going` (`-k`) was added for driving a whole
base-system set: it attempts every package, **skips a failed package's
dependents** (checked via runtime deps in topo order, so the report shows root
causes not a cascade), and prints a `built / failed / skipped` summary. Exit is
still `1` if anything failed. The `streq` dispatch absorbed the flag without a
parser change. See the [base-system runbook](../guides/base-system-build.md).

## Amendment (1.1.7) — a refused recipe in a directory

A recipe can hold text that takumi cannot take as it was written: a list with a
comma or a bracket missing, or a string with a NUL. The parser reports it as a
fault, also when no recipe comes out. `list`, `order` and `build` do not load such
a file. Each of them prints one line, with the path, for each list with a mistake
and for the first key with a NUL in each section, and exits `1`. Another key with a
NUL in the same section is named once the first is repaired. Beyond that:

- `list` prints the other recipes first.
- `order` prints no order. One without the refused recipe, or without its
  dependencies, could be wrong.
- `build` prints no plan and builds nothing, also with `--keep-going`.

A `.cyml` file that gives no recipe for another reason, such as a required field
that is missing or an unknown hardening name, is still left out of all three
without a word. `validate` says "parse failed" for it.
