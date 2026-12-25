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
**Server-stage** (agnos has no `/bin/sh` and no namespaces; it has had `fork#96` since 1.56.54), gated on
the agnos build-surface items filed as **agnos 1.51.x (c)/(d)/(e)**. Today every build step runs as
`/bin/sh -c <step>`, and takumi starts `/bin/rm` and `patch -p1` itself (all in `src/build.cyr`); the
sandbox needs `unshare(CLONE_NEWUSER|NEWNET)`, Landlock and `/proc/*/uid_map`, and agnos has none of them.

- [ ] **M5 — agnos-native build-step executor**: replace `/bin/sh -c` with a structured
      step executor over agnos's exec surface only (`spawn#3`/`execwait#37`/`spawn_path#43`
      run-to-completion ELF + `exec_redirect#62` + `waitpid#4`). Drop the `/bin/rm`/`patch` shell-outs for
      native FS ops. What it asked of agnos, as of agnos 1.58.2:
      - Done: exec from a spawned process (`execwait#37` nests since 1.57.7), and a longer command
        (`spawn_path#43` takes 1,024 bytes since 1.57.6, 127 before).
      - **Still needed:** more than 16 arguments and 16 environment entries, and more than 1,024 bytes of each.
        One link line has more.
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
- [ ] **Name every `.cyml` file that gives no recipe.** `list`, `order` and `build` leave one out without a word when a
      required field is missing or a hardening name is unknown; only `validate` reports it. (A file with a list or a
      string that cannot be taken as written is named since 1.1.7.) To decide: a warning, or an error. A tree can hold
      `.cyml` files that are no recipes, such as bazaar's `cyrius.cyml`.
- [ ] **Sources and packages over 2000 MiB**: see the next section.

## Large sources and packages (over 2000 MiB)

Eight zugot recipes are over the limit, and `python-pytorch` is 36 MiB under it. The list, and the steps in the other repos,
are in zugot's roadmap, under "Packages over 2 GB". Here, in this order:

- [ ] **Unpack gzip sources and place plain files without holding them.** Unlocks `librewolf`, `noto-fonts` and
      `nvidia-cuda-toolkit`. Nothing it needs is missing: cyrius 6.7.24's own sankoch (2.10.2) has `tar_open_gzip`,
      `tar_read` and `tar_close`. Today `_src_read` takes the whole file into one block and
      `_src_extract` the whole tar into another (`src/source.cyr`).
      - Map the archive read-only (`mmap_file_ro` in the stdlib), so that its size does not matter. The hash is already
        checked in pieces.
      - Walk a gzip one with `tar_open_gzip`, and copy a plain file in chunks.
      - `SRC_MAX_BYTES` and `FETCH_MAX_ARTIFACT` then guard the disk and no longer memory. `chromium` is 5,429 MiB to download and
        24,104 unpacked. Look at the free space first, and say so when there is not enough.
      - A gzip source that is damaged leaves nothing behind today, because it is inflated before the first file is
        written, and the tests hold that. Walked in pieces, it needs a pass that only checks, or a clean-up.
- [ ] **The same for zstd, xz and bzip2**, as sankoch's cursors for them land. sankoch plans them for 2.10.6, 2.10.7 and
      2.10.8 (it moved them; the newest release, 2.10.5, has none, and needs cyrius 6.8.1). xz unlocks
      `chromium`, `firefox`, `qt6-webengine`, `rust` and `llvm`. `linux` takes 1.5 GB of memory to unpack now, and would
      take a few MB.
- [ ] **Choose where builds go.** `/tmp/takumi-build` is fixed (`_cli_build_root`), and `/tmp` is often memory.
      `chromium`'s source alone is 24 GB. A `--build-root <dir>`, which the sandbox then allows writes to, also answers
      "Two takumi runs at once" below.
- [ ] **Let a recipe ask for more than an hour** for a step: "Per-recipe build timeout override", above. A browser takes
      longer on most machines.
- [ ] **Write a package without holding it.** `_ark_write` reads every file into one block and compresses it into another
      (`src/ark_format.cyr`), 4 GB for a package of 2000 MiB. The format needs no change: its sizes are 64-bit.
      - Needs a DEFLATE encoder that hands out its output. sankoch has none, and its roadmap at 2.10.5 does not list one:
        ask for it there.
      - The compressed length comes before the data and is part of the root hash. Write it as zero, fill it in at the end,
        and hash the finished file from the start.
      - The same input must still give the same bytes.
      - ⚠ Release ark's half first. An ark that stops at 2000 MiB refuses such a package. Few need it: `nvidia-cuda-toolkit`
        certainly, `llvm` perhaps.
- [ ] **More than one source for a recipe.** `zen` is a set of changes to Firefox's source, and `brave` to Chromium's. Their
      scripts download it, and a build has no network. The format is zugot's to agree on.

## Format / tooling

- [x] **File modes in the `.ark`** — done at 1.1.5: format v2 records each file's and
      directory's mode, and ark applies it
      ([ADR 0016](../adr/0016-file-modes.md), ark ADR 0004). ark reads v2 since 1.5.3, which is
      released.
- [ ] **Owner and group in the `.ark`** — format v2 records neither, so a file
      belongs to whoever installs it, and a setgid program can only be setgid root.
      Nothing in zugot needs more today.
- [x] **Fuzz harness for the tar/PAX/GNU, `.ark` and recipe parsers** — done at 1.1.7 (`tests/takumi.fcyr`):
      seeded damage to valid inputs, the same rounds every run, in CI with `cyrius fuzz --poison=ab`.
- [ ] **Coverage-guided fuzzing** — cyrius has no AFL/libFuzzer equivalent (6.7.24), so the harness above
      finds only what its damage happens to reach. Re-check when the toolchain ships one.
- [x] gzip multi-member grow-retry (SEC-18). sankoch grows the buffer, and the suite now unpacks
      `.tar.gz` files of 18 and of more than 250 members.
- [x] **`[deps.sigil]` did nothing** — dropped at 1.1.7, and `[deps.sankoch]` with it. cyrius 6.7.24 carries newer
      ones than both asked for.
- [ ] **Two takumi runs at once destroy each other's work**: the build root is always `/tmp/takumi-build`, and the
      test suite deletes it. It needs a path per run, or a lock. See `--build-root` under *Large sources and packages*.

## Known residuals (accepted at 1.0)

- **SEC-11** (timeout escape via double-fork) — documented; closed by the PID
  namespace item above. The build is unprivileged + DESTDIR-only and recipes are
  trusted, so this is defense-in-depth, not a containment hole.
- The sandbox is **not** a containment boundary against a *malicious* recipe
  (recipes are trusted/curated). See the audit's threat model.

## Adopting cmdit (CLI parsing)

Surveyed 2026-10-14 against cmdit 1.2.6; every function named here is still in 1.5.3, which is
released and on cyrius 6.7.24, so nothing blocks this. Demand-gated, not a forced
sweep, and the lowest priority of the tier-2 verb tools: the CLI is small and already has the
shape cmdit wants — a pure, vec-driven `cli_dispatch` ([ADR 0003](../adr/0003-cli-surface.md))
and 0/1/2 exit codes matching `CMDIT_EXIT_*`. The gain is `--version`/`-V`, `--`, strict
unknown-flag errors, completions, and losing the nested `if` ladder. (`src/flags.cyr` is
CFLAGS/LDFLAGS assembly, not argument parsing.)

**Hand-rolled today**

- `src/main.cyr` copies `argv(1..)` into a vec; `cli_dispatch` (`src/cli.cyr`)
  `streq`s 6 commands — `version`, `help`, `validate`, `list`, `order`, `build`. `-h`/`--help`
  match only in the command slot. No global flags, no `--version`/`-V`, no
  `--` (`takumi --version` → "unknown command", exit 2). All output, errors included, is stdout.
- `build`: `--execute`/`-x`, `--keep-going`/`-k`, `--require-sandbox`,
  `--signing-key <path>`. The first other token is `<dir>`; later ones, unknown flags included,
  are dropped. An unknown flag (or `--help`) before the dir *becomes* the dir
  (`build --frob d` → "build: not a directory: --frob", exit 1).
- `validate` takes every token as a path; `list`/`order` read `args[1]` and ignore the rest.

**Site → cmdit**

- 6 `cmdit_verb` rows (`version`/`help` stay verbs beside the auto flags); no verb →
  `_print_usage`, exit 0; unknown → `cmdit_error(h) == CMDIT_ERR_UNKNOWN_VERB` keeps
  "unknown command: X" + usage + exit 2.
- `build`: child handle — `cmdit_bool(vh, 120, "execute", …)`, `cmdit_bool(vh, 107, "keep-going",
  …)`, `cmdit_bool(vh, 0, "require-sandbox", …)`, `cmdit_str(vh, 0, "signing-key", 0, …)` +
  `cmdit_metavar` — then `cmdit_parse_verb`, dir = `cmdit_positional(vh, 0)`, and the unchanged
  `cmd_build`. `list`/`order` keep "missing <dir>" + exit 2; `validate` takes all
  positionals (or `cmdit_verb_trailing_after(h, <id>, 0)` to keep every-token-is-a-path).
- `cmdit_version(h, takumi_version())` with `cmdit_new("takumi")` prints `takumi <VERSION>` to stdout,
  byte-identical to `cmd_version`. Keep `_print_usage` as the
  help body: it is stdout and has per-command synopses that generated help cannot render
  (named-positional help is cmdit v2 backlog).

**Gaps (none block)**

- takumi's help is stdout, exit 0. cmdit's plain help renderers write to stderr; `cmdit_help_fd(h, 1)`
  and `cmdit_verbs_help_fd(h, 1)` write to stdout, if takumi ever wants generated help.
- `cmdit_dispatch_argv` wants `argv[0]`; `cli_dispatch` takes the tail vec. Keep
  `cli_dispatch(args)` as the ADR 0003 seam and materialize `["takumi", args…, 0]` inside it, so
  no test needs rewriting.

**Migration**

- [ ] `cyrius.cyml`: no stdlib `flags` to drop; `args` + `io` already in `[deps] stdlib`. Add:
  ```
  [deps.cmdit]
  git = "https://github.com/MacCracken/cmdit.git"
  tag = "1.5.3"
  modules = ["dist/cmdit.cyr"]
  ```
- [ ] Amend ADR 0003, which rejected a flag parser as "heavier than needed … can be revisited if
  option parsing grows".
- [ ] Tests: the "cli" groups of `tests/takumi.tcyr` (exit codes via `cli_dispatch`) pass
  unchanged; add `--version`, `-V`, `build --help`, an unknown `build` flag (now exit 2), `--`.
  `tests/takumi.fcyr` has no CLI target.
- [ ] Output identity: `scripts/integration.sh` mostly checks exit
  codes, so also diff stdout + stderr of `takumi`, `help`, `-h`, `version`, `frobnicate`,
  `list`/`order`/`build` (plan) on `tests/fixtures` before vs after. Deliberate deltas: unknown
  `build` flags exit 2, and a dash-leading path needs `--`.

References: cmdit `README.md` and `docs/adr/0002-verb-dispatch.md` (identify-and-return,
nesting as re-entry); stiva `src/main.cyr` is the worked verb tool.
