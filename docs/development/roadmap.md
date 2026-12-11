# Development Roadmap

takumi **1.0.0** has shipped: a complete, hardened, reproducible, signed build
pipeline (parse → fetch → verify → extract → patch → sandboxed build → sign).
The full history of how it got here is in [`CHANGELOG.md`](../../CHANGELOG.md)
and git; this file tracks only **forward-facing** work.

> Process for each item below: one bounded feature per release, fully
> built + tested + benchmarked + documented, per [`CLAUDE.md`](../../CLAUDE.md).

## Sandbox hardening (post-1.0)

The build sandbox ships with network isolation + Landlock filesystem confinement
+ a wall-clock timeout (best-effort + reported, or fail-closed via
`--require-sandbox`). Remaining hardening:

- [ ] **PID namespace for the build step** — closes the documented residual
      **SEC-11** (a step that double-forks / `setsid`s escapes the timeout's
      process-group kill). Needs a double-fork PID-1 reaper. See
      [security-audit-2026.md](../compliance/security-audit-2026.md) +
      [ADR 0011](../adr/0011-build-sandbox.md).
- [ ] **seccomp syscall filtering** — restrict the syscall surface of build
      steps (deferred from the audit as a post-1.0 enhancement).
- [ ] **Mount namespace** — a private view of the filesystem for the build step.
- [ ] **Tighter Landlock write area** — confine to the per-package build dir +
      DESTDIR rather than the whole build root.
- [ ] **Per-recipe build timeout override** — currently a fixed per-step ceiling.

## Signing / supply chain (post-1.0)

- [ ] **`--require-signing`** — fail-closed when no signing key is supplied
      (mirrors `--require-sandbox`); today an unsigned build warns loudly.
- [ ] **Key management ergonomics** — key rotation guidance; optional
      hardware-backed / external signer.

## Sovereign build on AGNOS (ark v2 path — M5/M6, server-stage)

takumi's share of the **ark v2 sovereignty path** — the BUILD half of self-hosting
("build agnos on agnos"), the deepest gate. Orchestration spine:
[`agnosticos/docs/development/planning/ark-v2-sovereignty-path.md`](https://github.com/MacCracken/agnosticos/blob/main/docs/development/planning/ark-v2-sovereignty-path.md).
**Server-stage** (agnos has no shell/fork/namespace), gated on the agnos build-surface
items filed as **agnos 1.51.x (c)/(d)/(e)**. Today every build step runs via
`exec_vec(['/bin/sh','-c', wrapped])` (`src/build.cyr:25,136,236`) + shells out to
`/bin/rm`, `patch -p1` (`build.cyr:155`); the sandbox needs `sys_fork`×4 /
`unshare(CLONE_NEWUSER|NEWNET)` / Landlock / `/proc/*/uid_map` — agnos has none.

- [ ] **M5 — agnos-native build-step executor**: replace `/bin/sh -c` with a structured
      step executor over agnos's exec surface only (`spawn#3`/`execwait#37`/`spawn_path#43`
      run-to-completion ELF + `exec_redirect#62` + `waitpid#4`). **Needs agnos 1.51.x:**
      nested exec from a spawned proc (execwait#37 refuses re-entry → drive `spawn_path#43`
      + poll-`waitpid#4`), and argv/env cap raises (127 B path+argv, 1024 B/16-entry env are
      too small for build invocations). Drop the `/bin/rm`/`patch` shell-outs for native FS ops.
- [ ] **Build confinement on agnos**: either an **agnos-native capability-bounded sandbox**
      (matches the capability-per-action posture; **converges with Phase 20 / agnos 1.51.x (e)
      "Native sandbox-confinement primitives" — consume that, don't double-build**), or an
      explicit no-op-with-warning at server bring-up. Resolve what `--require-sandbox`
      fail-closed *means* on agnos.
- [ ] **Native store/index writer (M2 producer side)**: index built `.ark`s into the
      content-addressed local store + signed native index nous/ark resolve against (the
      producer gate that makes M2's store non-empty). Define the format with zugot.
- [ ] **M6 — self-host**: drive zugot's `build-order.txt` (225-pkg topo) through the native
      executor on a booted agnos; the `marketplace/MacCracken/*` set (builds via `cyrius build`)
      is the first proving ground. Acceptance: agnos rebuilds a slice of its own base from
      zugot recipes, indexes the `.ark`s natively, nous resolves, ark installs — apt-free, QEMU + iron.

## Recipe + build features

- [ ] Parallel builds for independent packages
- [ ] Build caching / ccache integration
- [ ] Cross-compilation support
- [ ] `noarch` package support (scripts, docs, fonts)
- [ ] Epoch field for version comparison
- [ ] `provides` / `conflicts` / `replaces` fields
- [ ] Multiple source URLs per recipe (mirror/fallback)
- [ ] Explicit `backup` file list (beyond the `/etc/` heuristic)
- [ ] Build options / feature flags per recipe
- [ ] `size_compressed` in the manifest
- [ ] **`.zip` sources** — zugot's `base/bun` and `desktops/fmt` expect one to be
      unpacked. sankoch has a zip reader; the path guards of ADR 0002 must apply.
- [ ] **Sources over 2000 MiB.** `rust` (3,595 MiB) and `llvm` (2,062) in zugot's `base/`, and `nvidia-cuda-toolkit`
      (a 5 GiB plain file). A source and its unpacked form are in memory together today.
      - Archives: unpack as a stream. sankoch has it for gzip (`tar_open_gzip`), and schedules xz, bzip2 and zstd
        in its 2.10.x line. That would also cut the memory for every other source.
      - Plain files: copy in chunks, with no need to hold one in memory.
      - A package has the same limit, in takumi and in ark. An LLVM or CUDA package may need that raised too.

## Format / tooling

- [x] **File modes in the `.ark`** — done at 1.1.5: format v2 records each file's and
      directory's mode, and ark applies it
      ([ADR 0016](../adr/0016-file-modes.md), ark ADR 0004). ⚠ ark ≤ 1.5.2 refuses
      v2 packages, so ark 1.5.3 has to be released first.
- [ ] **Owner and group in the `.ark`** — format v2 records neither, so a file
      belongs to whoever installs it, and a setgid program can only be setgid root.
      Nothing in zugot needs more today.
- [ ] Fuzz harness for the tar/PAX/GNU + `.ark` parsers — blocked on a Cyrius
      AFL/libFuzzer equivalent (re-check when the toolchain ships one).
- [x] gzip multi-member grow-retry (SEC-18). sankoch grows the buffer, and the suite now unpacks a 17-member
      and a 256-member `.tar.gz`.
- [ ] **`[deps.sigil]` does nothing.** It asks for 3.14.0, but the stdlib's own `sigil` leaf (3.13.15) wins, and
      every build warns "refusing to overwrite stdlib leaf 'sigil'". Drop the entry, or stop the leaf being
      pulled in.
- [ ] **Two takumi runs at once destroy each other's work**: the build root is always `/tmp/takumi-build`, and the
      test suite deletes it. It needs a path per run, or a lock.
- [ ] **`pie` reaches shared libraries.** `-pie` goes into `LDFLAGS` for every link, so a package that also links a
      `.so` through `LDFLAGS` fails. `coreutils` does, at `libstdbuf.so`.

## Cyrius pin bumps (filed by cyrius)

- [ ] **Declare `sakshi` in `[deps] stdlib` before bumping to cyrius ≥ 6.6.18** (filed 2026-10-06 from
      cyrius 6.6.18, P4 option 2). ⛔ Nothing to do until cyrius 6.6.18 is tagged and out and the sigil /
      sandhi regenerations against it have shipped. takumi declares `sandhi` but not `sakshi`; the
      vendored `lib/sandhi.cyr` fold includes nothing and calls `sakshi_span_enter` /
      `sakshi_span_exit`, and `lib/sakshi.cyr` reached takumi's `lib/` only because sigil's `.deps`
      sidecar over-reported it. From 6.6.18 a sidecar names only what its bundle needs, so once sigil
      regenerates takumi's build fails with `undefined function 'sakshi_span_enter'`, and the 6.6.18
      CLI prints the remedy under the error:
      `hint: 'sakshi_span_enter' is defined by stdlib leaf 'sakshi' — add it to [deps] stdlib in cyrius.cyml`.
      Remedy: add `"sakshi"` to `[deps] stdlib`, `cyrius deps`, rebuild; repeat while a `hint:` line names
      another leaf. Harmless to keep after cyrius 6.6.19 re-vendors the folds with their requires blocks.
      Detail: cyrius `docs/development/ecosystem-migration-6.6.18.md`.

### Recorded by cyrius 6.7.6 (2026-10-08) — git first

⛔ Needs cyrius >= 6.7.6 — nothing to do until cyrius 6.7.6 is tagged; then at your pin bump:

- **Git first: a `path` beside `git` / `tag` becomes a dev override** (here: `sigil`).
  From 6.7.6 it is read only in local mode (`CYRIUS_LOCAL=1`, `CYRIUS_LOCAL=<dep,dep>` or `--local`).
  With no switch, `cyrius deps` / `build` resolve the TAG (commit pin checked) and print one `hint:`
  line naming the checkout not used, so a local build and CI compile the same code.
- Local mode prints a `local:` line per override and builds from `build/local-deps/` without writing
  `lib/` or `cyrius.lock`; a hand-written `include "lib/<dep>.cyr"` sees the override there too (the
  compiler's `CYRIUS_LIB_OVERLAY`, set by `cyrius`).
- The first default resolve adds commit pins for these deps to `cyrius.lock` — a one-time diff.
- CI lock guards and `sed`-the-path-out steps can become `cyrius deps --locked`.
- Reference: the cyrius guide's *Git first; local development is a switch (6.7.6)*.

## Known residuals (accepted at 1.0)

- **SEC-11** (timeout escape via double-fork) — documented; closed by the PID
  namespace item above. The build is unprivileged + DESTDIR-only and recipes are
  trusted, so this is defense-in-depth, not a containment hole.
- The sandbox is **not** a containment boundary against a *malicious* recipe
  (recipes are trusted/curated). See the audit's threat model.

## Adopting cmdit (CLI parsing)

Surveyed 2026-10-14 against cmdit 1.2.6 (1.3.0 has the same API). Demand-gated, not a forced
sweep, and the lowest priority of the tier-2 verb tools: the CLI is small and already has the
shape cmdit wants — a pure, vec-driven `cli_dispatch` ([ADR 0003](../adr/0003-cli-surface.md))
and 0/1/2 exit codes matching `CMDIT_EXIT_*`. The gain is `--version`/`-V`, `--`, strict
unknown-flag errors, completions, and losing the nested `if` ladder. (`src/flags.cyr` is
CFLAGS/LDFLAGS assembly, not argument parsing.)

**Hand-rolled today**

- `src/main.cyr:22-33` copies `argv(1..)` into a vec; `cli_dispatch` (`src/cli.cyr:488-548`)
  `streq`s 6 commands — `version`, `help`, `validate`, `list`, `order`, `build`. `-h`/`--help`
  match only in the command slot (`cli.cyr:496-498`). No global flags, no `--version`/`-V`, no
  `--` (`takumi --version` → "unknown command", exit 2). All output, errors included, is stdout.
- `build` (`cli.cyr:513-543`): `--execute`/`-x`, `--keep-going`/`-k`, `--require-sandbox`,
  `--signing-key <path>`. The first other token is `<dir>`; later ones, unknown flags included,
  are dropped. An unknown flag (or `--help`) before the dir *becomes* the dir
  (`build --frob d` → "build: not a directory: --frob", exit 1).
- `validate` takes every token as a path (`cli.cyr:500-503`); `list`/`order` read `args[1]` and
  ignore the rest (`cli.cyr:505-512`).

**Site → cmdit**

- 6 `cmdit_verb` rows (`version`/`help` stay verbs beside the auto flags); no verb →
  `_print_usage`, exit 0; unknown → `cmdit_error(h) == CMDIT_ERR_UNKNOWN_VERB` keeps
  "unknown command: X" + usage + exit 2 (`cli.cyr:545-547`).
- `build`: child handle — `cmdit_bool(vh, 120, "execute", …)`, `cmdit_bool(vh, 107, "keep-going",
  …)`, `cmdit_bool(vh, 0, "require-sandbox", …)`, `cmdit_str(vh, 0, "signing-key", 0, …)` +
  `cmdit_metavar` — then `cmdit_parse_verb`, dir = `cmdit_positional(vh, 0)`, and the unchanged
  `cmd_build` (`cli.cyr:435`). `list`/`order` keep "missing <dir>" + exit 2; `validate` takes all
  positionals (or `cmdit_verb_trailing_after(h, <id>, 0)` to keep every-token-is-a-path).
- `cmdit_version(h, takumi_version())` with `cmdit_new("takumi")` prints `takumi <VERSION>` to stdout,
  byte-identical to `cmd_version` (`cli.cyr:68-71`). Keep `_print_usage` (`cli.cyr:48-64`) as the
  help body: it is stdout and has per-command synopses that generated help cannot render
  (named-positional help is cmdit v2 backlog).

**Gaps (none block)**

- cmdit's help renderers write stderr only; takumi's help is stdout, exit 0. Keeping
  `_print_usage` sidesteps it; a stdout-target help render is a candidate append-only cmdit
  addition if takumi ever wants generated help.
- `cmdit_dispatch_argv` wants `argv[0]`; `cli_dispatch` takes the tail vec. Keep
  `cli_dispatch(args)` as the ADR 0003 seam and materialize `["takumi", args…, 0]` inside it, so
  no test needs rewriting.

**Migration**

- [ ] `cyrius.cyml`: no stdlib `flags` to drop; `args` + `io` already in `[deps] stdlib`
  (`cyrius.cyml:14`). Add after `[deps.sigil]`; no pin bump (cmdit's dist compiles on 6.6.2).
  1.3.0 is untagged as of 2026-10-14; 1.2.6 is the same API.
  ```
  [deps.cmdit]
  git = "https://github.com/MacCracken/cmdit.git"
  tag = "1.3.0"
  modules = ["dist/cmdit.cyr"]
  ```
- [ ] Amend ADR 0003, which rejected a flag parser as "heavier than needed … can be revisited if
  option parsing grows".
- [ ] Tests: `tests/takumi.tcyr:2653-2662` and `:2693-2717` (exit codes via `cli_dispatch`) pass
  unchanged; add `--version`, `-V`, `build --help`, an unknown `build` flag (now exit 2), `--`.
  `tests/takumi.fcyr` is a stub with no CLI target.
- [ ] Output identity: `scripts/integration.sh` (`:44-65`, `:95-388`; `ci.yml:61`) checks exit
  codes only, so also diff stdout + stderr of `takumi`, `help`, `-h`, `version`, `frobnicate`,
  `list`/`order`/`build` (plan) on `tests/fixtures` before vs after. Deliberate deltas: unknown
  `build` flags exit 2, and a dash-leading path needs `--`.

References: cmdit `README.md` and `docs/adr/0002-verb-dispatch.md` (identify-and-return,
nesting as re-entry); stiva `src/main.cyr` is the worked verb tool.
