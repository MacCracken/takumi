# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.0] - 2026-12-30

**A package says which system it is for, Linux or AGNOS, and one recipe can make both.** 1308 → 1371 passed / 0 failed.

### Added

- **`[source.agnos]` in a recipe**, beside `[source]` or alone: where the program for AGNOS comes from. It takes the same keys. `[source]` is
  for Linux, as before. A recipe with `arch = "any"` has one source, which fits every system. See
  [ADR 0018](docs/adr/0018-the-system-a-package-is-for.md).
- **`takumi build <dir> --system agnos`** builds the packages for AGNOS, into `/tmp/takumi-build/out-agnos`. Recipes without a source for the
  system are left out and named, and it exits 1 when none is left. Without the option it builds for Linux, into `out` as before.
- **`system` in a package's manifest**: `linux`, `agnos` or `any`. The `.ark` format is still v2, and ark 1.5.5 installs these packages as
  before.
- **`TAKUMI_SYSTEM`** in the environment of the build steps, with the same three names.

### Changed

- **A section `[source.<name>]` other than `[source.agnos]` is an error.** It was passed over. No recipe in zugot has one.
- **Every package differs from the one 1.1.7 made** by the line in its manifest, also with the same `SOURCE_DATE_EPOCH`.

## [1.1.7] - 2026-12-24

The move from cyrius 6.7.18 to 6.7.24, and seven faults of 1.1.6 that it brought to light. The `.ark` format is the same
v2.

### Fixed

- ⚠ **Files that a build step writes from a heredoc were damaged.** takumi changed every line of a recipe that starts
  with `[section]` into `[[section]]`, also inside a multi-line step. So a systemd unit was installed with `[[Unit]]`, a
  desktop file with `[[Desktop Entry]]`, and a shell test that starts a line became `[[ … ]]`. In zugot that is 150
  lines in 60 of the 574 recipes, in bazaar 10 lines in 5 of the 90. **Packages built from those recipes need a
  rebuild**, except four: in `coreutils`, `cyim`, `firecracker` and `owl` only shell tests are concerned, and bash
  gives `[[ -f x ]]` the same answer as `[ -f x ]`. Where `/bin/sh` is another shell, they need it too. The rewrite
  is gone, because cyrius's TOML parser reads `[section]` itself.
- **`ark_read` could read outside the package and crash.** An unsigned package can give any size for a file in its
  index. One larger than the data that is left, or a negative one, was hashed all the same. Such a package is refused
  now.
- **`ark_read` changed strings that contain a backslash.** The TOML parser had already un-escaped the manifest, and
  `ark_read` did it again: a description with `C:\new` came back with a newline in it. An element of `groups` or
  `depends` that holds a quote was split in two. The bytes that `ark_write` produces were right. A manifest whose
  `groups` or `depends` is not an array of quoted strings is refused now; `ark_write` makes none.
- **Arrays in a recipe are read as TOML.** A quoted name inside a comment counted as an element, a name in single
  quotes was dropped, and escapes were left as written.
- ⚠ **A list that is not an array of quoted names is refused**, with a message that names it: `groups`, `patches`,
  `runtime`, `build` and `hardening`. 1.1.6 took what it found between double quotes. So `["a" "b"]`, where the comma is
  missing, was read as two names. A name without quotes and a string in place of the array were dropped without a word,
  and a quote missing at the end of a line dropped the names on the lines after it. A name in triple quotes, which TOML
  allows, is refused too.
- **A string that holds a NUL (`\u0000`) is refused**, in a recipe and in a package's manifest. The text ended there
  without a word: a build step lost the rest of its commands, a package's name its last part.
- ⚠ **`takumi list`, `order` and `build` name every recipe that is refused for one of these two**, and end with 1, as
  `validate` does. `list` prints the other recipes first. `order` prints no order and `build` builds nothing, because
  an order without such a recipe, or without its dependencies, could be wrong. That holds also when the mistake leaves no
  recipe to read. With the closing `]` missing, for example, a list takes the `[source]` section after it with it. 1.1.6
  left such a recipe out of all three without a word.
- None of zugot's 574 recipes and bazaar's 90 is refused for these two rules, and none of their lists reads differently.
- **Every package said that `takumi/1.0.0` built it.** The stamp now carries the real version, from the same place as
  `takumi version`.

### Changed

- **cyrius 6.7.24**, from 6.7.18.
- **sankoch and sigil come from the stdlib again** (2.10.2 and 3.14.9). It carries newer ones than the two `[deps]` entries
  asked for, and the entry for sigil had no effect but a warning in every build. The program is 2,560,544 bytes,
  from 3,097,080.
- ⚠ **Packages differ byte for byte from 1.1.6's**, because the stamp in the manifest is another one. The compressed
  data is the same. A rebuild with the same takumi is still identical.
- `lib/agnosys.cyr` and `lib/sankoch-tar.cyr`, which nothing uses any more, are gone.
- The `LICENSE` notice says version 3 of the License only, as `cyrius.cyml` always did.
- CI downloads the cyrius installer before it runs it, so a failed download stops the job there, and checks `lib/` and
  `cyrius.lock` against the pin with `cyrius deps --locked`.

### Added

- **A fuzz harness** (`tests/takumi.fcyr`, which was a stub): it damages packages, source archives, recipes and
  source URLs in about 40,000 rounds from a fixed seed. CI runs it with `cyrius fuzz --poison=ab`. It is not guided by
  coverage. Without the index check above, it crashes the reader.
- The [roadmap](docs/development/roadmap.md) has a plan for sources and packages over 2000 MiB.

### Known

- A `.cyml` file that gives no recipe for another reason, such as a required field that is missing or an unknown
  hardening name, is still left out of `takumi list`, `order` and `build` without a word. `takumi validate` says "parse
  failed" for it. No recipe of zugot or bazaar is one.

### Verification

- `cyrius test`: 1172 → **1308 passed, 0 failed**. New: a recipe whose steps hold lines that start with `[`, the arrays
  above, 26 lists that are or are not arrays of names, NULs, what each command answers when a recipe in the directory is
  refused, manifest strings with every escape, manifests that `ark_write` would not write, index sizes that are too
  large, one byte too large and negative, and the version against `VERSION`.
- `scripts/integration.sh` compares what `validate` (its errors), `list`, `order` and `build` print, word for word, for a
  recipe with a comma missing, one with a bracket missing before `[source]`, and one with a NUL in a hardening name.
- Fifty-eight mutants of the new code each failed a test or `scripts/integration.sh`.
- The check of a list agrees with Python's `tomllib` on the lists in 1.7 million short texts made of quotes, commas,
  brackets, comments and line breaks, and so do the names. Two differences are known: triple quotes are refused, and a
  backslash that starts no escape stays as written. What stands behind the closing bracket on its line is not looked at,
  as before.
- All 574 zugot recipes and bazaar's 90, parsed by 1.1.6 and by this: no field differs but the steps, and the same
  ones validate. `takumi list` and `takumi order` print the same for both trees.
- The same two recipes built by 1.1.6 and by this. The one with no line that starts with `[` gives the same package but for
  the stamp and the root hash. The other installs `[[Unit]]` with 1.1.6, and `[Unit]` with this.
- `scripts/integration.sh` passes, the zugot sweep included (570 of 574 recipes validate, as with 1.1.6 on the same
  recipes). It waits for its local servers now, up to 30 seconds. A fixed second was too short on a busy machine and
  made it fail.
- Benchmarks, 1.1.6 → this, in turns on a busy machine. The lowest of 34 runs each: `ark_write_26_files_signed`
  9.27 → 2.81 ms, `sha256_1mb` 9.63 → 1.20 ms, `extract_tar_gz_10x400` 445 → 319 µs, `extract_tar_xz_10x400` 572 → 455 µs.
  14 of the 15 are faster by that measure. `create_file_list_26_files` was 8 % slower (496 → 536 µs), so it was measured
  again with the parser alone. The lowest of 150 runs each: `create_file_list_26_files` 554 → 484 µs, `parse_full_recipe`
  59.4 → 45.8 µs.

## [1.1.6] - 2026-12-10

### Fixed

- **A source that unpacks to more than 16 MiB failed**, with "decompression failed (damaged, truncated or too
  large)". takumi's own limit was 256 MiB, but the tarball reader it calls stops at 16 MiB unless told otherwise.
  It is told now. In zugot this blocked 27 first-party recipes, `cyrius` among them, and 59 of the 155 archives
  that `base/` uses, for example `bash`, `coreutils` and `perl`.
- `ark_read` stopped at the same 16 MiB. It reads whatever `ark_write` produces.
- **A package over the limit is refused when it is built**, with that reason. takumi used to write it, and no ark
  could read it.
- **`pie` broke packages that link shared libraries.** Its `-pie` went into every link, and after `-shared` that
  makes the linker look for a `main()`. takumi now asks `cc` whether it makes PIE programs by default, as zugot's gcc
  does, and then adds nothing. Where it does not, the flags stay and a warning says so, so no program loses the
  protection unnoticed ([ADR 0017](docs/adr/0017-pie-follows-the-compiler.md)).
- **A step could not hard-link a file from one directory to another**, or rename it there ("Invalid cross-device
  link"). The sandbox refused it even inside the build root. It is allowed there now, and still refused in or out
  (Linux 5.19; [ADR 0012](docs/adr/0012-landlock-fs-confinement.md)).

### Changed

- **The limit for a source, what it unpacks to, and a package's files is 2000 MiB, up from 256.** `linux`, `gcc`,
  `glibc`, `binutils`, `boost`, `nodejs`, `linux-firmware` and `amd-ucode` were over the old one. It is not a
  round 2 GiB because ark reads a package into one block, and its allocator's largest is 2 GiB. ⚠ ark 1.5.4 is
  the first that can install a package with more than 16 MiB of files.
- **Memory goes back to the system after each unpack and each package** (`src/scratch.cyr`). It used to stay with
  takumi until the end of the run, under the compilers it starts. Unpacking `linux` peaks at 1.5 GB, and
  `amd-ucode`, an 886 MB download, at 2.7 GB. Writing a package of 2000 MiB that does not compress peaks at
  4 GB, where joining the file in memory first would have taken 6.
- **A failed unpack says when size was the reason**: "the source is larger than 2000 MiB, or unpacks to more than
  that". "decompression failed (damaged or truncated)" now means only that. New `SRC_ERR_NO_MEMORY`.
  `ark_write` returns -5 for a package over the limit and -6 for no memory.
- **sankoch 2.10.1 is a `[deps]` entry of its own**, the `tar` profile, not cyrius's stdlib copy. cyrius 6.7.18 carries
  2.8.9, which has no way to raise the limit for a tarball. Go back to the stdlib copy once cyrius carries a
  newer one.
- ⚠ **Packages differ byte for byte from 1.1.5's**, because the newer sankoch compresses a little better. The
  format is the same v2. A rebuild with the same takumi is still identical.
- A `.tar.lz4`, or any LZ4 stream, is an archive now, and is unpacked.

### Known

- `rust` (3,595 MiB) and `llvm` (2,062 MiB) unpack to more than 2000 MiB and are refused. They need unpacking as a
  stream: see the [roadmap](docs/development/roadmap.md).

### Verification

- `cyrius test`: 1074 → **1172 passed, 0 failed**. New: a 17 MiB source in gzip, xz, bzip2 and zstd, each held to
  its size and to one byte less; a 257 MiB one; an LZ4 source; a 17 MiB package written and read back; one a byte
  over the limit refused; the scratch allocator, and that nothing is held after a success or a failure; a shared
  library and a program built with `pie`; links and renames inside the build root, and refused into it and out of
  it. Nineteen mutants of the new code each fail a test.
- **The eight `base/` sources above unpack with every file the same** as Python's `tarfile` reads it (367,155
  files): `linux` in 35 s, `gcc` in 27 s, `linux-firmware` in 71 s.
- **Real builds in the sandbox:** 26 of the 27 blocked zugot recipes build and install with ark; `ai/ifran` unpacks
  but needs a network to compile. A package of exactly 2000 MiB builds, and ark installs it with the same bytes; one
  a byte larger is refused.
- **52 `base/` libraries: 22 built with 1.1.5, 39 with this.** `brotli`, `c-ares`, `lvm2`, `mimalloc`, `nspr`, `openssl` and
  `python` failed on `pie`, and `e2fsprogs` on hard links. The other 9 could not be downloaded the first time. Every
  program in all 39 is position-independent. The 13 that are left fail for reasons of their own, listed in zugot's
  roadmap.
- **`coreutils` 9.11 builds with `pie` set**, and its own tests go from 6 failures and 2 errors to 1 failure (557 pass,
  175 skipped). That one wants to write to `/tmp`, which the sandbox refuses on purpose.
- Benchmarks, median of 3 runs: `extract_tar_gz_10x400` 257.2 → 192.5 µs, `extract_tar_xz_10x400` 289.5 → 267.2 µs,
  `ark_write_26_files_signed` 3.110 → 2.996 ms, `create_file_list_26_files` 241.0 → 240.3 µs. The gains come from
  the newer sankoch; mapping and unmapping the buffers costs about 15 µs of them.
- `scripts/integration.sh` passes, the local zugot sweep included (566 of 571 recipes validate, as before).
- Binary: 3,283,648 → 3,097,080 B, because the `tar` profile leaves out codecs takumi does not use.

## [1.1.5] - 2026-12-10

### Breaking

- **Packages are now `.ark` format v2. ark 1.5.2 and earlier refuse them** with "package read or
  verification failed".
  - *To migrate:* release and install ark 1.5.3, which reads v2, before publishing packages built with
    this takumi. Old packages keep installing. Rebuild one to give it modes.

### Added

- **The `.ark` records the mode of every file and directory**, as the build left it in `$PKG`. Until
  now the package said nothing about modes, so no program installed from one could run, and shakti lost
  its setuid bit. Format v2 adds a `u16` to each file-index entry, covered by the root hash and the
  signature. The choice, and the alternatives, are in [ADR 0016](docs/adr/0016-file-modes.md).
  - Allowed: `06777` on a file and `03777` on a directory. A setuid or setgid file may not be writable
    by its group or others. Anything else fails the build, and the reader refuses it.
  - `ark_read` still reads v1, with the mode reported as not recorded (`ARK_MODE_NONE`).
  - In a v2 package, a flag, algorithm or file type that the reader does not know makes it unreadable.
    v1 readers ignored those, so v1 had no safe way to add a field.

### Fixed

- **A file takumi could not read was left out of the package without a word.** Mode 4111 is the likely
  case. Now the build fails and names it. The same goes for a fifo, which used to hang the build.
- **The operator's umask no longer reaches the package.** takumi created the directories it unpacks
  under that umask, and a step such as `cp -r . $PKG/usr/share/x` carried their modes along. Nothing
  recorded them before, but now two umasks would give two different packages. They are 0755 always.

### Verification

- `cyrius test`: 998 → **1074 passed, 0 failed**. The 998 are unchanged.
- `scripts/integration.sh`: 35 → **37 checks** with the local zugot sweep, all passing. New: the
  `.ark` holds 4755 for a file installed that way, and builds under umask 022 and 077 are
  byte-identical (they differ without the fix).
- **Real builds of zugot's `shakti` and `sit`**, installed by ark 1.5.3 into a scratch root:
  `/usr/bin/shakti` is 4755 and `/usr/bin/sit` is 0755. A rebuild of each is byte-identical.
- Benchmarks, median of 3 alternating runs: `create_file_list_26_files` 262.9 → 221.6 µs (one `lstat`
  an entry instead of two calls), `ark_write_26_files_signed` 2.861 → 2.856 ms, `extract_tar_gz_10x400`
  221.0 → 236.6 µs (one more `chmod` for each directory created).

## [1.1.4] - 2026-12-10

### Added

- **A source can be one plain file, not only an archive**: a released binary
  (`shakti-0.7.4-x86_64-linux`) or a data file (`cacert-2026-03-19.pem`). After the sha256 check it
  is copied into the build's source directory under the name at the end of its URL, mode 0644, and
  the build steps start beside it. Until now every such recipe failed with "source extract failed".
  New `unpack_source` in `src/source.cyr`; the rule is in
  [ADR 0015](docs/adr/0015-plain-file-sources.md).
  - It is a plain file only if neither its name nor its contents say "archive". A damaged or
    truncated archive still fails, and so does a `.zip`, which takumi cannot unpack.
  - The file name must be letters, digits and `. _ - + ~`, starting with a letter, digit or `_`.
    Anything else fails the build: a GitHub asset's name is not covered by the sha256.
  - The 256 MiB cap applies, as it does to archives.
- **A failed unpack says why**, on a line under "build: source extract failed".

### Fixed

- **`github_release` sources never downloaded.** The asset lookup asked sandhi for the path
  `assets.0.name`, but sandhi's lookup walks nested objects only, never an array, so it found no asset
  and the build stopped with "source fetch failed". The 1.1.3 binary and an earlier 1.1.0 one
  both fail this way, and sandhi has never documented arrays, so it was probably so since 0.9.2. The
  release is now read with bayan's JSON parser (`_gh_pick_asset_url`, `src/fetch.cyr`). `_gh_json_path`, which
  built that path, is gone.
- **The source directory is emptied before each build.** It used to keep the last build's source, so a
  rebuild could start in the wrong directory, fail on a symlink that was already there, or install an
  older file that matched the same pattern. A `local = true` recipe keeps its directory, because takumi
  never fills that one.
- **An uncompressed tar cut inside a header is now an error.** It used to extract with its later
  entries missing.

### Verification

- `cyrius test`: 879 → **998 passed, 0 failed**. 877 of the 879 are unchanged. The other two checked
  the `assets.0.name` path itself; they are replaced by tests of the asset lookup.
- `scripts/integration.sh`: 29 → 34 checks, plus the optional local zugot sweep, all passing. The new
  ones build a plain-file source over loopback, twice, and check that one with the wrong sha256 never
  reaches the source directory.
- Real builds of zugot's `shakti` and `ca-certificates`: both fail at 1.1.3 and now build. The
  packaged files hash to the recipes' `sha256`, a rebuild is byte-identical, and shakti is mode 4755 in
  the staged tree.
- ⚠ The `.ark` file does not carry that mode. Format v1 has no field for it, for any package
  ([roadmap](docs/development/roadmap.md)).
- Extraction speed is unchanged: `extract_tar_gz_10x400` 239.8 → 238.8 µs, `extract_tar_xz_10x400`
  275.0 → 271.0 µs.

## [1.1.3] - 2026-12-10

### Changed

- **Toolchain `6.6.2` → `6.7.18`; `[deps.sigil]` tag `3.9.9` → `3.14.0`.** `cyrius lib sync --full`
  re-vendored the committed `lib/` from the 6.7.18 snapshot (113 files). Among the folds: sandhi
  1.9.16 → 1.13.7, sakshi 2.5.1 → 2.5.10, bayan 1.5.5 → 1.11.1, sankoch 2.7.14 → 2.8.9, and the
  sigil fold 3.12.16 → 3.13.15. New files: `alloc_cx`, `poison`, `tls_hostid` and `unicode/`.
  `cyrius.lock` went from 104 rows to 114, plus a commit pin for sigil 3.14.0 (`87382c1`). Under
  6.7.6's git-first rule, the first default resolve adds that pin.
- **Which sigil is compiled.** The build compiles the toolchain's sigil fold (3.13.15), not the
  3.14.0 tag. sandhi requires `lib/sigil.cyr`, so the resolver copies the stdlib leaf first. It then
  refuses the dep artifact of the same name and warns "refusing to overwrite stdlib leaf 'sigil'".
  The tag is cloned and its commit is pinned, but its bundle is never compiled. takumi uses only
  sigil's SHA-256, Ed25519 and hex helpers. Since 6.7.6 the `path = "../sigil"` line is a dev
  override read only in local mode (`CYRIUS_LOCAL=1`); a default build builds the tag.
- **Key lookups use `bayan_toml_get_by_cstr`** in place of the deprecated `toml_get`
  (`src/parse.cyr` `_get_cstr` / `_get_int` / `_get_array_cstrs`, `src/ark_format.cyr`
  `_man_get_str` / `_man_get_arr`). bayan 1.11.0 (cyrius 6.7.17) deprecated the bare alias, which
  forwards to the same function, so nothing changes at run time. Every key passed is a C-string
  literal.

### Fixed

- **The 6.6.2 build failure is gone.** At the 6.6.2 pin these all failed with "refusing to emit
  binary with 2 reachable undefined function(s)" (`sakshi_span_enter` / `sakshi_span_exit`): the
  host build, `tests/takumi.tcyr`, the fuzz harness and the bench. sandhi 1.9.16 calls sakshi's
  span functions, but its bundle had no Requires block, and takumi never declared `sakshi`. sakshi
  got into scope only through sigil's `dist/sigil.deps` sidecar. That sidecar named sakshi in sigil
  3.12.16 – 3.13.7 and no longer does, and the local `../sigil` checkout (which the pre-6.7.6
  `path` override read) is now 3.14.0. At 6.7.18, sandhi 1.13.7's compile-verified Requires block
  includes `lib/sakshi.cyr` itself.
- **`src/ark_format.cyr:65` wrote one byte too many.** The "ark: str_builder grow failed\n" message
  is 29 bytes but was written with length 30, so a NUL also went to stderr. Found by cyrlint's
  write-length rule (cyrius 6.7.11).

### Verification (6.6.2 → 6.7.18)

- Host build: failed → OK (3,274,784 B). `tests/mkfixture.cyr` builds and writes an `.ark`.
- `cyrius test` (`tests/takumi.tcyr`): compile error, 0 passed / 1 failed → **879 passed,
  0 failed**.
- `cyrius fuzz` and `cyrius test tests/takumi.fcyr`: compile error → 1 passed, 0 failed.
- `cyrius bench tests/takumi.bcyr`: compile error → all 15 benchmarks run.
- `scripts/integration.sh`: "BUILD FAILED" → all 29 checks in CI's scope pass. The optional local
  zugot sweep, which CI does not run, orders all 535 packages but validates 538 of 563 recipes
  against its floor of 539, so the script exits 1. The
  pre-migration 6.4.43 binary gives the same 538, recipe by recipe, so the drop comes from the
  local `../zugot` checkout, not from this change.
- `cyrius fmt --check`: clean → clean. `cyrius lint src/*.cyr`: 0 warnings → 1 (the new
  write-length rule) → 0 after the fix. `cyrius deps --verify` and `--locked`: clean.
- `cyrius build --agnos`: fails at both pins, for a reason that predates this change. takumi's
  sandbox calls Linux-only syscalls that agnos does not define (`sys_landlock_*`, `sys_prctl`,
  `sys_setsid`, `sys_execve`, `sys_utimensat`). It also uses Linux arities for `sys_lstat`,
  `sys_readlink`, `sys_symlink` and `sys_waitpid`, plus `WNOHANG`. 6.7.18 removed only the
  `sakshi_span_*` and `sys_getgid` entries from the list.
- The new advisory "large static data (170,048 bytes)" comes from the libraries: an empty
  program built with takumi's `[deps]` reports 168,640 bytes.

## [1.1.2] - 2026-09-11

### Changed

- **Toolchain `6.4.43` → `6.6.2`.** Migrated to the `Result` value form:
  2 first-party file(s) changed. Every surface re-verified — build, tests, and any
  bench/fuzz/distlib target the repo ships.


## [1.1.1] — 2026-07-10 — source extraction on sankoch's shared tar cursor

### Changed
- **Source extraction now uses sankoch's shared tar cursor** (`tar_open_auto` /
  `tar_next`). `extract_archive` kept its own ustar/v7 parser (checksum, PAX
  `x`/`g`, GNU `L`/`K`, path/symlink safety, gzip/xz/bzip2 dispatch); that
  parser was lifted into sankoch 2.5.0 (`tar.cyr`) so takumi, agnova, and any
  other consumer share one implementation. `src/source.cyr` drops ~440 lines of
  duplicated parsing (≈660 → 219 lines): takumi now provides only the
  filesystem sink, maps the cursor's error taxonomy back to its `SRC_ERR_*`
  codes, and re-applies its stricter policy (reject **absolute** symlink targets
  — the shared cursor leaves that to the consumer). Behavior is unchanged (all
  extraction + guard tests green) and, as a bonus, **`.tar.zst` is now supported**
  (the cursor sniffs + inflates it via sankoch's new zstd decoder).
- **Toolchain: migrated to cyrius 6.4.43** (`cyrius.cyml` pin 6.3.38 → 6.4.43;
  `cyrius lib sync --full` re-vendored the committed `lib/` snapshot, which now
  carries sankoch 2.5.1 with `tar.cyr` + `zstd.cyr`). Full build + `takumi.tcyr`
  suite pass under the new toolchain.

## [1.1.0] — 2026-07-03 — cache-contract output filename + cyrius 6.3.38

### Changed
- **Toolchain: migrated to cyrius 6.3.38** (`cyrius.cyml` pin; `cyrius lib sync
  --full` re-vendored the committed `lib/` stdlib snapshot, which now includes
  bayan 1.0.4 — so takumi's own TOML parser gains `"""` multi-line support,
  matching the folded stdlib). Suite green: 892/0.
- **`build --execute` output filename now matches ark's cache contract.** A
  produced package is written to `<out>/<sanitize(name)>-<sanitize(version)>.ark`
  (was `<out>/<name>.ark`, versionless). ark's consumer path
  (`ark_marketplace_cache_path`) computes `<cache>/<name>-<version>.ark` with
  both fields sanitized (keep `[A-Za-z0-9-_]`, everything else — notably `.` —
  mapped to `_`), so a takumi-built `.ark` now lands where `ark install <name>`
  looks for it (e.g. `curl` `8.20.0` → `curl-8_20_0.ark`). This closes the
  producer→consumer filename gap in the sovereign install-by-name chain. New
  `_sanitize_fname` helper replicates ark's `sanitize_filename` byte-for-byte;
  covered by `cli: _sanitize_fname` / `cli: _ark_out_path` unit tests plus the
  `cli commands: fixtures` build round-trip (892 assertions, 0 failed).

### Fixed
- **`scripts/integration.sh` now finds produced packages by the new
  `<name>-<version>.ark` name.** The end-to-end harness hardcoded the old
  `<name>.ark` paths, so after the filename change above all six
  artifact-existence checks failed (local build, loopback fetch, patch, PAX
  long-path, GNU long-name, reproducible build) even though every
  `build --execute` exited 0. Replaced the hardcoded paths with an `arkpath`
  helper that globs `<name>-*.ark` (version-agnostic, so it won't re-break on a
  fixture version bump). Harness green again: `integration: PASS`.

## [1.0.2] — 2026-07-03 — cyrius 6.3.35 toolchain migration

### Changed
- **Toolchain: cyrius pin `6.2.20` → `6.3.35`** (current ecosystem toolchain, matching
  nous 1.3.1 / ark 1.3.0 / agnova 0.4.0). Full suite green (884 passed) on 6.3.35, and
  the real CLI binary is rebuilt from current source (the checked-in `build/takumi` had
  gone stale — a stub printing "takumi ready" for every command).
- **`sigil` dependency `3.8.0` → `3.9.9`** (`cyrius.cyml`; `cyrius.lock` regenerated).
- **Re-vendored `lib/` from the 6.3.35 stdlib snapshot** (`cyrius lib sync --full`) —
  notably sankoch `2.4.3` → `2.4.7`, which carries sankoch's bzip2 undersized-array fix
  (`pos[6]→[48]` / `present[16]→[128]`). The stale committed `2.4.3` was the sole cause
  of a `bzip2_compress` SIGSEGV in the extract-archive tests; `cyrius deps` alone does
  not overwrite committed `lib/` files, so a full lib sync was required. No sankoch
  change was needed — it fixed this at 2.4.4 and the stdlib already ships the fix.

### Fixed
- **Three waitpid var-bombs in `src/sandbox.cyr`.** The child wait-status buffers were
  `var stbuf[1]` — 1 u64 slot (8 B) under the pre-6.3.13 heap-local model, but 1
  **byte** on the stack since cyrius 6.3.13, so `sys_waitpid`'s 4-byte status write
  (read back via `load32`) overran the frame. Sized to `var stbuf[8]`.

## [1.0.1] — 2026-06-30 — mkfixture: build symlink-bearing `.ark` fixtures

### Added

- **`tests/mkfixture` — a host tool that builds a `.ark` from a package dir.**
  Walks a package fake-root via `create_file_list` (auto SHA-256 + symlink
  classification through `lstat`/`readlink`), hand-builds a minimal manifest, and
  `ark_write`s an unsigned `.ark`. Built to produce the symlink-bearing fixture
  (`/lib/libfoo.so.1` + `/lib/libfoo.so` → `libfoo.so.1`) that proved the ark v2 M3
  on-agnos `.ark`-with-symlinks install round-trip (`agnos/scripts/ark-install-smoke.sh`).
  Exercises `ark_write`'s symlink-entry path end to end. No change to takumi's
  shipped build pipeline.

## [1.0.0] - 2026-06-17

First stable release. takumi builds `.ark` packages from CYML recipes for AGNOS:
a complete, hardened, reproducible, signed build pipeline. No functional change
since 0.11.6 — this is the 1.0 milestone (version + a documentation sweep);
toolchain pinned to Cyrius 6.2.20.

### Milestone — all v1.0 criteria met

- **Builds real packages end to end**: parse → fetch (HTTPS, streaming, native
  TLS) → verify (SHA-256 hard gate) → extract (tar `ustar`/`v7`/PAX/GNU over
  gz/xz/bz2, path-traversal-guarded) → patch → **sandboxed** build (unprivileged
  network namespace + Landlock filesystem confinement + wall-clock timeout) →
  package (reproducible `.ark`, **ed25519-signed**). Demonstrated on real
  autotools/C builds; `build --execute --keep-going` drives a whole recipe set.
- **Reproducible** builds (`SOURCE_DATE_EPOCH`): same recipe + sources → byte-
  identical `.ark`. **Integrity** (SHA-256 root + per-file) and **authenticity**
  (ed25519 via `--signing-key`). Build order over the full dependency graph.
- **Documentation**: architecture overview, guides (building packages, base-
  system runbook), worked examples, 14 ADRs, and a completed pre-v1 security
  audit (`docs/compliance/security-audit-2026.md`).
- **Pre-v1 security audit fully remediated** (0.11.1 review → 0.11.2–0.11.5
  fixes): all critical/high/medium/low findings closed; one documented
  trusted-recipe residual (PID-namespace timeout escape, SEC-11).
- Clean `cyrius audit` (fmt + lint 0 warnings + vet + deny); 884 tests; benchmark
  suite over the hot paths.

### Summary of the 0.8 → 1.0 arc

Source extraction + `.ark` format/signing (0.8.x) → CLI + recipe source model +
build execution + HTTPS source download + build cwd (0.9.x) → patch application,
v7/PAX/GNU tar, streaming download, build sandbox (network/Landlock/timeout),
real-package builds, full-graph order + reproducibility + guides (0.10.x) →
base-system driver, security audit + remediation, package signing (0.11.x).

## [0.11.6] - 2026-06-17

Toolchain bump + pre-v1 confirmation pass. No behavior change.

### Changed

- **Toolchain pin → Cyrius 6.2.20** (was 6.2.19); re-vendored `lib/` (sandhi
  1.6.5 → 1.6.7). Build is drift-free; the streaming-download API takumi uses is
  unchanged.
- Builder stamp + `takumi_version()` → 0.11.6.

### Verified

- Full gate green on 6.2.20: build OK · 884 tests · fmt/lint(0)/doc/vet/deny
  clean · integration PASS (fetch / patch / PAX / GNU / sandbox / signing /
  keep-going / reproducible) · benchmarks flat. **All 8 v1.0 criteria met and
  the security audit fully remediated — ready to tag 1.0.0.**

## [0.11.5] - 2026-06-17

Security remediation, cluster 4 (final) — **package signing**. Closes the last
audit finding (SEC-02, CRITICAL); **the pre-v1 security audit is now fully
remediated**. 884 tests (was 871). See
[security-audit-2026.md](docs/compliance/security-audit-2026.md).

### Security

- **SEC-02 (CRITICAL) — packages are now signed.** The build called
  `ark_write(…, 0)` (seed 0 → unsigned), so every package had integrity but **no
  authenticity**. New **`--signing-key <path>`** supplies the ed25519 seed (64
  lowercase hex; trailing whitespace trimmed), validated and threaded into
  `ark_write`. **Fail-closed on a bad key** (`--signing-key` given but
  missing/malformed → build fails, never silently unsigned); **loud warning when
  absent** (`WARNING: no --signing-key; produced packages will be UNSIGNED`) so
  the unsigned state is never silent. Signed `.ark`s verify on read (root hash +
  ed25519 + per-file hashes). Model in
  [ADR 0014](docs/adr/0014-package-signing-key.md).

### Added

- Tests (+13): `_cli_load_signing_seed` (missing / short / non-hex → rejected;
  valid hex64 → 32-byte seed); end-to-end signed (`apk_signature != 0`) vs
  unsigned vs bad-key-fails-the-build.

### Changed

- Builder stamp + `takumi_version()` → 0.11.5. **All audit findings resolved**
  (SEC-11 documented residual) → v1.0 criterion 7 met.

## [0.11.4] - 2026-06-17

Security remediation, cluster 3 — **`.ark` reader robustness**. Closes the
audit's HIGH parser finding + a low; the reader is now safe against malformed/
hostile packages (relevant to the `ark` consumer). 871 tests (was 868). See
[security-audit-2026.md](docs/compliance/security-audit-2026.md).

### Security

- **SEC-05 (HIGH) — bounded `.ark` parsing** (`src/ark_format.cyr`). `ark_read`
  previously trusted every length/offset/count field, so a malformed package
  could drive an out-of-bounds read (`str_new`/`memcpy` past the buffer) or an
  OOM-sized `alloc(u_len)`. Now a new `_ark_in(off, len, r)` bounds check (
  overflow-safe; against the root-hash-verified content region `[0, r)`) gates
  **every** field read — manifest length, index count, per-entry path/sha/
  linkpath/size/offset, and the data block. `u_len` is additionally capped at
  `ARK_MAX_DATA` (256 MiB) and every `alloc` is null-checked. Any violation
  returns 0 (malformed), never reads OOB.
- **SEC-16 (LOW)** — manifest ints (`release` / `size_installed` / `build_date`)
  are clamped non-negative on read (`_man_uint`), so a hostile manifest can't
  feed a consumer a negative value.

### Added

- Regression test: a hash-valid but structurally-malformed `.ark` (manifest
  length far past the buffer, re-hashed so it passes the root-hash gate) is
  **rejected (0), not OOB-read**.

### Changed

- Builder stamp + `takumi_version()` → 0.11.4. Only the SEC-02 CRITICAL (package
  signing) remains open from the audit → 0.11.5.

## [0.11.3] - 2026-06-17

Security remediation, cluster 2 — **sandbox hardening**. Closes the audit's
HIGH sandbox finding + four mediums + a low, and adds `--require-sandbox`. 868
tests (was 859). See
[security-audit-2026.md](docs/compliance/security-audit-2026.md).

### Security

- **SEC-04 (HIGH) — userns map failures no longer silent** (`src/sandbox.cyr`).
  `_sandbox_apply_netns` now distinguishes "unshare refused" (clean, may run
  un-isolated) from "unshare ok but uid/gid map write failed" (process mapped to
  `nobody` — would mis-own files): the latter **always aborts the step**, never
  runs degraded.
- **SEC-08 (MEDIUM) — sandbox-setup failures are surfaced.** A layer that can't
  be applied warns to stderr (`takumi: sandbox: WARNING …`); the new
  **`--require-sandbox`** flag makes such a step **fail-closed** instead of
  running degraded.
- **SEC-09 (MEDIUM) — Landlock confines to the build root.** Writes are now
  restricted to the build root (passed in) + read/write of existing `/dev`
  nodes, not blanket `/tmp`; `TMPDIR` is pointed inside the build dir (build
  prelude) so scratch stays confined. Removes the hidden "build root must be
  under /tmp" coupling.
- **SEC-10 (MEDIUM) — arch-correct timeout sleep.** The poll loop used
  `syscall(7)` (= `poll`, x86_64 only); aarch64 now uses `ppoll` (73) — no
  busy-spin / wrong wall clock on aarch64.
- **SEC-15 (LOW) — `/dev` narrowed** to read/write existing nodes (`/dev/null`
  etc.); no device/socket/FIFO creation or removal rights.
- **SEC-11 (MEDIUM) — documented.** A step that double-forks / `setsid`s escapes
  the timeout's process-group kill; a PID namespace would close it (needs a
  double-fork PID-1 reaper) — deferred as a trusted-recipe residual, noted in
  the sandbox header + audit.

### Changed

- **Sandbox availability probes now validate the *complete* setup**, not just
  the first syscall: `sandbox_net_available` runs the full unshare + uid/gid-map
  writes, and `sandbox_fs_available` runs the full Landlock ruleset +
  `restrict_self` — each in a throwaway child. So `isolate`/`confine` reflect
  reality: a host that allows `unshare(CLONE_NEWUSER)` but refuses the `uid_map`
  write (some CI kernels) is reported **unavailable** and runs un-isolated,
  rather than passing the probe and then aborting every step on the SEC-04
  guard. This is what makes the SEC-04 fail-closed safe across hosts.
- Sandbox policy is now an `SbCfg` struct (`sbcfg_new`) threaded through
  `exec_build` / `_run_step` / `exec_vec_sandboxed` (was positional flags),
  carrying isolate / confine / require / build-root / timeout. `cmd_build` and
  the CLI report which layers are active + the require mode.
- Builder stamp + `takumi_version()` → 0.11.3.

### Verified

- Live: build-root confinement blocks a write to `/tmp` outside the build root
  (normally user-writable) while `$PKG` writes succeed; a real GNU hello
  `./configure && make && make install` still compiles + runs under the tighter
  Landlock policy + `TMPDIR` redirect.
- Tests (+9): `/dev` mask excludes make/remove; `SbCfg` round-trips its fields.

## [0.11.2] - 2026-06-17

Security remediation, cluster 1 — **input hardening**. Closes the audit's two
memory-safety findings in the tar parser (1 critical, 1 high) + four
network/recipe-input findings. 859 tests (was 847). See
[security-audit-2026.md](docs/compliance/security-audit-2026.md).

### Security

- **SEC-01 (CRITICAL) — PAX `size=` overflow** (`src/source.cyr`). `_pax_decimal`
  now rejects values that would overflow i64 (guard before the `*10`), so a
  crafted `size=` can't wrap negative and bypass the write bound. The write sink
  is also made overflow-safe: reject `esize < 0`, bound via `esize > tar_len -
  pos` (never compute `pos + esize`).
- **SEC-03 (HIGH) — PAX record-length overflow.** `_pax_parse` guards the `rlen`
  accumulation and breaks if `rec_end` would wrap below the record start — no
  negative loop index / OOB read.
- **SEC-06 (MEDIUM) — https-only.** `url_has_valid_scheme` now accepts `https://`
  only, with a **loopback carve-out** for plaintext `http://` to `127.0.0.1` /
  `localhost` / `[::1]` (local mirrors/tests; bytes never leave the host).
  Loopback-prefix spoofs (`127.0.0.1.evil`) are rejected.
- **SEC-07 (MEDIUM) — malformed sha256 is now an error** (was a warning), so a
  bad digest is rejected at validation, not late at the fetch gate.
- **SEC-12 (LOW)** — the GitHub-resolved `browser_download_url` is re-validated
  (scheme) before download.
- **SEC-13 (LOW)** — the streaming download is capped at `FETCH_MAX_ARTIFACT`
  (256 MiB) via a counting sink (the buffered `max_response_bytes` doesn't apply
  to the streaming path) — bounds a disk-exhaustion DoS.
- **SEC-14 (LOW)** — `SRC_MAX_BYTES` lowered to the allocator ceiling (256 MiB)
  so the cap is honest; the three extraction allocs are null-checked
  (`SRC_ERR_TOO_LARGE`).

### Added

- Regression tests: PAX overflow headers (huge `size=`; 20-digit record length)
  extract safely with no crash/OOB and the real entries intact; the https-only +
  loopback-carve-out scheme matrix; malformed-sha-is-an-error.

### Changed

- Builder stamp + `takumi_version()` → 0.11.2. No critical/high findings remain
  open from cluster 1; next is 0.11.3 (sandbox hardening).

## [0.11.1] - 2026-06-17

Pre-v1 security audit (review only; no behavior change). Closes the audit half of
v1.0 criterion 7. 847 tests.

### Added

- **`docs/compliance/security-audit-2026.md`** — a threat-model-driven, per-stage
  review of the whole pipeline (parse → fetch → verify → extract → patch →
  sandboxed build → sign), with an external comparison to makepkg/ebuild/Nix/
  sbuild, a residual-risk statement, and a remediation plan. **22 findings: 2
  critical, 3 high, 6 medium, 6 low, 5 informational** — each verified against
  the cited `file:line`.
  - **Critical**: PAX `size=` decimal overflow → bounds bypass → OOB heap read
    into the output file (`src/source.cyr`); packages produced **unsigned**
    (`ark_write(…, 0)` — the signing seed is never supplied).
  - **High**: PAX record-length overflow → OOB read; userns map-write failures
    silently mis-own files; the `.ark` reader trusts length/offset fields
    (OOB/OOM in the consumer).
  - Medium/low: `http://` accepted vs the https-only invariant; malformed sha is
    a warning not an error; Landlock apply-failure fail-open + grants all of
    `/tmp`; aarch64 timeout sleep uses the wrong syscall; no streaming size cap;
    `/dev` over-granted; and more.
  - Confirmed solid: the sha256 verify-before-extract gate (no bypass), shell
    quoting, path-traversal + symlink lexical guards, setuid/setgid/sticky
    stripping, fork/exec hygiene, reproducibility.

### Changed

- Builder stamp + `takumi_version()` → 0.11.1.

### Remediation (next)

- **0.11.2** input hardening (PAX overflow guards + https-only + sha-error +
  URL/size caps); **0.11.3** sandbox hardening (fail-closed maps, surface
  Landlock failures, confine to build root, aarch64 sleep, PID namespace);
  **0.11.4** `.ark` reader bounds; **0.11.5** package signing / key management.
  No critical/high is accepted as residual — all land before 1.0.

## [0.11.0] - 2026-06-17

Base-system build driver + operator runbook — `build --execute --keep-going`
drives a whole recipe set, surviving per-package failures with a summary. Closes
v1.0 criterion 1. 847 tests (was 845).

### Added

- **`build --execute --keep-going` (`-k`)** (`src/cli.cyr`). Attempts every
  package in topo order instead of stopping at the first failure; a failed
  package's **dependents are skipped** (not cascade-failed — checked via runtime
  deps in topo order); prints a `build summary: N built, M failed, K skipped (of
  T)` with the failed/skipped name lists. Per-package lines name the failing
  phase. Exit `1` if anything failed, `0` only if all built. Default (without
  `-k`) is unchanged: fail-closed, stop at the first failure.
  - Refactor: per-package build extracted to `_cli_build_one`; sandbox-mode probe
    to `_cli_sandbox_report`. No behavior change to the default path.
- **Operator runbook** `docs/guides/base-system-build.md` — prerequisites
  (toolchain, build deps, userns/Landlock, disk), the one command, reading the
  report, the sandbox, reproducibility tips.
- Tests (+2): `--keep-going` over a local dir succeeds (exit 0) and dispatches
  via `-k`. Integration: a three-recipe set (ok / failing / dependent) asserts
  exit 1, the dependent is skipped, and the summary is printed.

### Changed

- `cmd_build` / `_cli_build_execute` take a `keep_going` flag; usage text +
  header comment document `-x`/`-k`. Builder stamp + `takumi_version()` → 0.11.0.

### v1 status

- **Criterion 1 (build the full base system) → met**: real builds are
  demonstrated end to end (GNU hello, 0.10.1), and the `--keep-going` driver +
  runbook make driving the full zugot set runnable + observable. A complete
  309-package compile remains an operator/CI activity (full toolchain host).
- Next in the 0.11.x arc: the pre-v1 security audit (criterion 7).

## [0.10.2] - 2026-06-17

GNU long-name tar headers — clears the last extraction backlog item, completing
real-world tar-format coverage (ustar + v7 + PAX + GNU). 845 tests (was 840).

### Added

- **GNU `L`/`K` long-name headers** (`src/source.cyr`). Typeflags `L` (76,
  long path) and `K` (75, long linkname) are intercepted before the entry
  dispatch — their data block is the full NUL-terminated name for the *next*
  entry — and applied as an override (precedence PAX per-file > PAX global > GNU
  long name > the header field). The override flows through the same
  `_tar_path_is_safe` traversal guard. This was the pre-PAX way of carrying
  paths > 100 bytes; real GNU-format tarballs use it. Mechanism noted in
  [ADR 0009](docs/adr/0009-pax-extended-headers.md).
- Tests (+5): a GNU `L` fixture (a > 100-byte name overriding the header
  placeholder) extracts to the long path. Integration adds a real
  `tar --format=gnu` loopback build over a long path; verified byte-identical to
  system `tar` on a real GNU-format archive during development.

### Changed

- Builder stamp + `takumi_version()` → 0.10.2.

### Notes

- This is a backlog cleanup before the pre-v1 security audit, so the extractor
  has no remaining "unsupported format" gap to audit around.

## [0.10.1] - 2026-06-17

Real-package builds — the fixes that make `build --execute` actually compile
real autotools packages, found by building GNU hello end to end. 840 tests
(was 835).

### Fixed

- **Extraction dropped file modes.** `extract_archive` wrote every file `0644`
  and ignored the tar header mode (offset 100), so a shipped `./configure`
  (0755) landed without `+x` → "Permission denied". Now `chmod`s each file to
  its recorded `mode & 0777` (rwx preserved; setuid/setgid/sticky dropped — a
  tarball must not introduce those).
- **Build environment had no `PATH`.** Steps `execve` with an empty env, so
  `gcc` couldn't spawn `cc1` ("C compiler cannot create executables"). The build
  prelude now bakes a standard `PATH`
  (`/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`).
- **Extraction dropped mtimes.** Files got the extraction wall-clock time, so
  `make` saw sources as newer than shipped generated files and tried to re-run
  autotools (failing without the tools). Now preserves the tar mtime (offset
  136) via `utimensat`, keeping the author's generated-vs-source ordering.

  All three are in [ADR 0013](docs/adr/0013-real-package-builds.md).

### Verified

- **GNU hello 2.12.1 built end to end**: fetch → verify → extract → `./configure`
  → `make` (real C compilation) → `make install` → `.ark`, all inside the
  sandbox (network isolation + Landlock + timeout). The product is a real ELF
  x86-64 PIE binary that runs (`Hello, world!`).
- Tests (+5): extraction preserves mode (`0755`, executable) + mtime (the hard
  guarantees). Integration adds a best-effort real `gcc`+`make` compile over
  loopback — tolerant + diagnostic, since a real compile under the full
  unprivileged user+net+Landlock sandbox depends on the runner's kernel /
  Landlock ABI / toolchain; it reports a diagnostic on failure rather than
  gating CI.

### Changed

- Builder stamp + `takumi_version()` → 0.10.1.

### Notes

- v1.0 criterion 1 (build the full base system): the pipeline now builds real
  packages (demonstrated end to end). A complete 309-package build is an
  operator/CI activity (needs every build dep + machine-hours); takumi's side —
  ordered, sandboxed, reproducible, real-compile builds — is done.

## [0.10.0] - 2026-06-17

Build sandbox, second bite — **Landlock filesystem confinement**: a build step's
writes are restricted to the build/temp area; the rest of the filesystem is
read-only to it. 835 tests (was 830).

### Added

- **Landlock filesystem confinement** (`src/sandbox.cyr`, hand-rolled on the
  `sys_landlock_*` / `sys_prctl` stdlib wrappers — no new dependency). Before
  `execve`, the build child creates a ruleset governing the full write/create/
  remove/exec access set and grants: `/` read+execute, `/tmp` read-write (holds
  the build root + `$PKG`/DESTDIR), `/dev` read-write (e.g. `/dev/null`), then
  `PR_SET_NO_NEW_PRIVS` + `landlock_restrict_self`. Net: the step can read/exec
  the whole system but can **only write** under `/tmp` and `/dev` — so `$PKG`
  works while `/usr`, `/etc`, `$HOME`, … are read-only. Model in
  [ADR 0012](docs/adr/0012-landlock-fs-confinement.md).
- **`sandbox_fs_available()`** — a side-effect-free Landlock ABI probe; the CLI
  reports network-isolation and filesystem-confinement modes separately before
  the build loop.
- `exec_vec_sandboxed` / `exec_build` / `_run_step` gained a `confine_fs` flag
  (alongside `isolate_net`); the CLI passes the probe result.
- Tests (+5): `sandbox_fs_available` boolean, and access-mask helper checks (RO
  excludes `WRITE_FILE`; RW includes `WRITE_FILE` + `MAKE_DIR`). Integration: a
  tolerant Landlock case (an out-of-build-area write is blocked when confinement
  is active).

### Verified

- Live, with a negative control proving the target is normally user-writable: a
  build step's write to `$HOME` was **blocked** (no file created) while its
  write to `$PKG` succeeded — network isolation + Landlock both active.

### Changed

- Builder stamp + `takumi_version()` → 0.10.0. (Minor version bump: the build
  sandbox is now substantively complete bar seccomp.)

### Known limitations

- Writable area is all of `/tmp` + `/dev` (protects every system location;
  tighter per-build confinement is future work). No seccomp / PID / mount
  namespace yet. Best-effort: where Landlock is unavailable the step runs
  unconfined (reported). Not a containment boundary against malicious recipes
  (recipes are trusted).

## [0.9.9] - 2026-06-17

v1 criteria closers — reproducible builds, full-graph order coverage, and the
first consumer guides + examples. 830 tests (was 819).

### Added

- **Reproducible build timestamp via `SOURCE_DATE_EPOCH`** (`src/package.cyr`
  `resolve_build_epoch`). The `.ark` writer was already deterministic; the build
  timestamp was the only floating input. `build --execute` now honors the
  reproducible-builds `SOURCE_DATE_EPOCH` standard, so the same recipe + sources
  + `SOURCE_DATE_EPOCH` yield a **byte-identical** `.ark` (falls back to the wall
  clock when unset/invalid). Integration proves it: two builds with a fixed
  `SOURCE_DATE_EPOCH` produce identical bytes. (v1.0 criterion 2.)
- **Full-graph build-order coverage** (v1.0 criterion 5). A hermetic test
  topologically orders a 312-package chain (> the 309-package base) and checks
  scale, correctness (every dependency precedes its dependent), and determinism;
  the integration harness runs `takumi order` over the entire zugot corpus as
  one graph (535 packages, no cycle).
- **Guides + examples** (v1.0 criterion 6) — `docs/guides/building-packages.md`
  (recipe format, CLI, pipeline, build environment, sandbox, reproducibility)
  and `docs/examples/hello/` (GNU hello with a real patch, annotated, with the
  recipe + patch files).
- Tests (+11): `_parse_uint_cstr` (strict decimal: value / -1 on empty / null /
  non-digit / leading space), `resolve_build_epoch` fallback, and the
  large-graph order test.

### Changed

- `build --execute` packaging uses `resolve_build_epoch(clock_epoch_secs())`.
- Corrected the stale CLI usage text + header comment (build execution has been
  implemented since 0.9.1; the help now documents `build [--execute]`).
- Builder stamp + `takumi_version()` → 0.9.9.

## [0.9.8] - 2026-06-17

Build sandbox, first bite — hermetic builds (network isolation) + a wall-clock
timeout on every build step. 819 tests (was 814).

### Added

- **`src/sandbox.cyr` — `exec_vec_sandboxed(args, timeout_ms, isolate_net)`**,
  now used by `_run_step` for every build phase:
  - **Network isolation** — the step runs in a fresh network namespace (only a
    down loopback, no external connectivity), created **unprivileged** via a
    user namespace (`unshare(CLONE_NEWUSER|CLONE_NEWNET)`) with an *identity*
    uid/gid map so the build keeps its real, non-root identity and files land
    with correct ownership. Sources are already fetched + verified, so builds
    need no network; cutting it makes them hermetic. Best-effort: where
    unprivileged user namespaces are unavailable, the step runs un-isolated.
  - **Wall-clock timeout** — the child leads a new session (`setsid`); a step
    exceeding the ceiling (1 h) is `SIGKILL`ed by **process group** (so
    `make`'s children die too) and reported as a build failure ("terminated
    abnormally"). Always applies, isolation or not.
  - **`sandbox_net_available()`** — a one-shot probe the CLI runs before the
    build loop; `build --execute` prints whether isolation is **active** or
    **unavailable**, then threads the mode into `exec_build`.
  Security model in [ADR 0011](docs/adr/0011-build-sandbox.md) (first
  installment of ADR 0005's deferred sandbox).
- Tests: hermetic exit-code passthrough, the timeout sentinel (`sleep 30` under
  a 300 ms ceiling → killed), empty-argv spawn error, and the probe returning a
  clean boolean. Integration: a tolerant network-isolation case (asserts the
  build saw 1 interface — loopback only — when isolation is active).

### Changed

- `_run_step` / `exec_build` take an `isolate_net` flag (CLI passes the probe
  result; the four `exec_build` test call sites pass `0` for determinism).
- Builder stamp + `takumi_version()` → 0.9.8.

### Verified

- Live: an isolated build step saw only `lo` via per-netns `/proc/net/dev` (host
  has 3 interfaces); its output files were owned by the real uid (1000, not
  `nobody` — identity map works); a `sleep 30` step under 300 ms was killed.

### Known limitations

- First bite only: **no filesystem confinement (Landlock) or seccomp yet**, no
  PID/mount namespace beyond network isolation, fixed 1 h per-step timeout (no
  per-recipe override). Isolation is best-effort (not fail-closed). All tracked
  on the roadmap. This is hermeticity + liveness hardening, not a containment
  boundary against malicious recipes (recipes are trusted).

## [0.9.7] - 2026-06-17

Streaming source download — the artifact is now streamed straight to disk, so
source size is no longer capped at 128 MiB in memory. Toolchain → 6.2.19
(sandhi 1.6.5). 814 tests.

### Changed

- **Source artifacts stream to disk** (`src/fetch.cyr`,
  `_sandhi_download_to_file`). Replaced the buffered `sandhi_http_get_opts`
  (which pre-allocates the whole body via `max_response_bytes`, capping us at
  128 MiB) with sandhi's streaming `sandhi_http_download(url, fd, opts)`: the
  body is flushed to the destination fd as it arrives and never held whole in
  memory. Source size is now bounded only by free disk and the 10-minute
  `total_ms` wall clock; the resident set during a fetch is fixed regardless of
  size. The GitHub release JSON is still fetched buffered (it's tiny). Model in
  [ADR 0010](docs/adr/0010-streaming-download.md).
- **Toolchain pin → 6.2.19** (re-vendored `lib/`, sandhi 1.6.3 → 1.6.5 — which
  ships the `sandhi_http_download` API takumi requested as first consumer in
  0.9.2). Build is drift-free.
- Removed `FETCH_MAX_BYTES` (the artifact path no longer has an in-memory cap);
  `FETCH_TOTAL_MS` (600 s) is the download backstop. Builder stamp +
  `takumi_version()` → 0.9.7.

### Verified

- A **180 MiB** source (188,753,920 bytes — over the old 134,217,728 cap)
  fetched → sha256-verified (exact match) → extracted → built → packaged
  end-to-end over a loopback server; the buffered path would have failed at this
  size. The existing loopback fetch / patch / PAX integration cases now exercise
  the streaming path (it's the only artifact-download path).

### Security

- Unchanged verify-before-use: the streamed file is sha256-checked against the
  recipe's pinned hash before extraction. Native TLS, no libssl dependency.

## [0.9.6] - 2026-06-17

PAX extended header support — `extract_archive` now parses POSIX.1-2001 PAX
headers (`x` per-file, `g` global) for `path`/`linkpath`/`size` overrides, so
modern long-path tarballs extract. 814 tests (was 795).

### Fixed

- **`extract_archive` rejected PAX tarballs.** OpenSSL 3.3.0 (PAX global `g`
  header) and CPython 3.12.3 (PAX per-file `x` header, a 108-byte path over the
  100-byte `ustar` limit) both failed with `SRC_ERR_UNSUPPORTED`. Found by
  surveying real upstream tarballs after the v7 work (0.9.5).

### Added

- **PAX extended header parsing** (`src/source.cyr`). Typeflags `x` (120,
  per-file) and `g` (103, global) are intercepted before the entry dispatch;
  their `len key=value\n` records are parsed (`_pax_parse`) for `path`,
  `linkpath`, and `size`, applied to the governed entry (precedence per-file >
  global > header), then consumed without emitting a filesystem entry. The
  per-file record resets after each entry; the global record persists. Other
  keys (`mtime`, `uid`, `comment`, …) are ignored. Model in
  [ADR 0009](docs/adr/0009-pax-extended-headers.md).
- Tests: a PAX fixture builder (`_tb_pax_record` with self-referential length
  framing, `_tb_emit_pax`) covering path override (long name beats the `ustar`
  placeholder), global-header tolerance, size override (`ustar` size 0 → PAX
  size 5), linkpath override, and — security — a malicious PAX `path=../escape`
  rejected with `SRC_ERR_UNSAFE_PATH`.
- Integration (`scripts/integration.sh`): a real `tar --format=pax` loopback
  build over a > 100-byte path, asserting the long path is reconstructed.

### Security

- PAX `path`/`linkpath` overrides flow through the **same** `_tar_path_is_safe`
  / `_symlink_target_is_safe` guards as the header fields — PAX adds no
  traversal surface (a `path=../escape` is rejected, covered by a test).

### Changed

- Builder stamp + `takumi_version()` → 0.9.6.

### Verified

- OpenSSL 3.3.0 (`g`) and CPython 3.12.3 (`x`, 108-byte path) extract
  **byte-identically to system `tar`** (full recursive content diff clean).

### Known limitations

- GNU long-name/long-link (`L`/`K`) extended headers remain unsupported
  (`SRC_ERR_UNSUPPORTED`) — deferred until a real tarball needs them.

## [0.9.5] - 2026-06-17

v7 (pre-POSIX) tar support — `extract_archive` now accepts the magic-less v7 tar
layout that real GNU release tarballs use, by gating header acceptance on the
checksum instead of the `ustar` magic. 795 tests (was 782).

### Fixed

- **`extract_archive` rejected real GNU release tarballs.** GNU hello 2.12.1 (and
  other GNU releases) ship as pre-POSIX **v7** tar — no `ustar` magic at offset
  257 — so extraction failed with `SRC_ERR_BAD_MAGIC` before verify/patch/build
  could run. Surfaced while confirming patch application (0.9.4) against a real
  project.

### Changed

- **Header validity is gated on the checksum, not the `ustar` magic**
  (`src/source.cyr`). The header checksum (offset 148) is a stronger, magic-
  independent "this is a tar header" signal and predates the magic field; it
  covers both `ustar` and v7. The initial sniff and the per-block loop now use
  `_tar_checksum_ok` and ignore the magic. v7 directories (regular typeflag with
  a trailing-slash name — v7 has no dir typeflag) are reclassified as
  directories. Security model + rationale in
  [ADR 0008](docs/adr/0008-v7-tar-checksum-gated-headers.md) (amends
  [ADR 0002](docs/adr/0002-source-extraction-safety.md)).
- Builder stamp + `takumi_version()` → 0.9.5.

### Added

- Tests: an in-memory v7 fixture builder (`_tb_finalize_v7` / `_tb_emit_file_v7`,
  checksum-valid + magic-less) — a v7 archive extracts, a pure-v7 trailing-slash
  directory is created as a directory, and a 512-byte non-tar block is still
  rejected by the checksum gate (no security regression).

### Verified

- Full pipeline confirmed live against the **real** `hello-2.12.1.tar.gz` (v7,
  magic@257 empty): fetch → verify (sha256) → extract → `patching file
  src/hello.c` → build → package — the case that failed before this release.

### Known limitations

- PAX (`x`/`g`) and GNU long-name (`L`/`K`) extended headers remain unsupported
  (`SRC_ERR_UNSUPPORTED`).

## [0.9.4] - 2026-06-17

Patch application — a recipe's `source.patches` are now applied to the extracted
source tree before the build, closing the **fetch → verify → extract → patch →
build → package** pipeline. 782 tests (was 775).

### Added

- **`apply_patches(recipe, cwd, patch_dir)`** (`src/build.cyr`) — applies each
  `source.patches` entry in order to the extracted source root by shelling out
  to the system `patch` (`patch -p1 -d <cwd> -i <file>`), `-p1` stripping the
  `a/` `b/` prefix of unified diffs. Fail-closed: returns `0 - (index+1)` of the
  first patch that fails; no patches → no-op. Patch files resolve under the
  recipes directory. Both paths are single-quoted (`_sh_squote`). Security model
  + the v7-tar follow-up in [ADR 0007](docs/adr/0007-patch-application.md).
- **Wired into `build --execute`** — `_cli_build_execute` applies patches after
  `extract_archive`, before `exec_build`; a patch failure stops the build (never
  packages un-patched source). The CLI threads the recipes `dir` as `patch_dir`.
- Tests: hermetic round-trip applies a genuine unified diff via the real `patch`
  tool and asserts the file changed, plus a non-applying patch returns non-zero.
- Integration (`scripts/integration.sh`): a loopback **fetch → verify → extract
  → patch → build → package** case with a `diff`-generated patch, asserting the
  build observed the change (needs `python3`+`tar`+`diff`).

### Verified

- Full pipeline confirmed live against **GNU hello 2.12.1** source with a real
  unified diff against `src/hello.c`: fetch → verify (sha256) → extract →
  `patching file src/hello.c` → build → package, the patched source landing in
  the fake-root.

### Changed

- Builder stamp + `takumi_version()` → 0.9.4.

### Known limitations

- Fixed `-p1` strip level; runtime dependency on `patch`.
- **v7 (pre-POSIX) tar** — surfaced while confirming against GNU hello: GNU
  release tarballs are often old v7 tar (no `ustar` magic), which
  `extract_archive` rejects (`SRC_ERR_BAD_MAGIC`) before patches run. Tracked on
  the roadmap as an extraction-layer follow-up.

## [0.9.3] - 2026-06-17

Build cwd = the extracted tarball root — the fix that makes `build --execute`
correct on real recipes. 775 tests (was 770).

### Changed

- **`exec_build` runs steps inside the extracted source root.** Tarballs
  conventionally unpack to a single top-level directory (e.g. `hello-2.12.1/`);
  `_build_cwd` now descends into it when the source dir holds exactly one
  entry and it's a directory (else uses the source dir, falling back to the
  build dir). Previously steps ran in the parent, so `./configure`/`make`
  couldn't find the source — this is what makes from-source recipes actually
  build. The cwd is computed once per build and threaded to every step.
- Builder stamp + `takumi_version()` → 0.9.3.

### Added

- Tests: `_build_cwd` (empty src → source dir; single root dir → descend;
  multiple top-level entries → source dir). The loopback integration build now
  exercises it — its recipe installs from `./README` relative to the extracted
  root.

## [0.9.2] - 2026-06-17

Source download over HTTPS — completing the `fetch → verify → extract → build
→ package` pipeline. The toolchain bump to **6.2.17 → 6.2.18** is folded into
this release. 770 tests (was 756).

### Added

- **`src/fetch.cyr` — HTTPS source download** via stdlib `sandhi` (HTTP/1.1+2,
  redirects, response cap, timeouts). `fetch_source(src, dest)` handles:
  - `url` sources → direct GET;
  - `github_release` → GET `releases/latest`, walk `assets.<i>` via dotted-path
    JSON, `_glob_match` the `release_asset` pattern, fetch the asset URL;
  - `local` → no-op (caller skips).

  Uses sandhi's **native TLS backend** (`sandhi_tls_use_native`) — no
  libssl/OpenSSL runtime dependency.
- **`build --execute` now fetches**: for non-local recipes it downloads the
  source, `verify_source_hash` against the recipe's pinned sha256 (**hard
  gate** — mismatch aborts; an unverified artifact is never extracted), then
  `extract_archive` and builds. Fail-closed throughout.
- Tests: `_glob_match` (`*`/`?`/literal/mismatch), GitHub API URL + JSON-path
  builders, `fetch_source(LOCAL)` dispatch. The integration harness drives the
  **full fetch → verify → extract → build → package** path against a loopback
  HTTP server (real download, no external dependency) — exit 0 with the `.ark`
  and installed file produced.
- [ADR 0006](docs/adr/0006-source-download.md) — source download.

### Changed

- Toolchain pin **6.2.17 → 6.2.18**; `lib/` re-vendored. `[deps] stdlib` gains
  `sandhi` + its stack (`net`/`tls`/`fdlopen`/`dynlib`/`mmap`/`async`), and
  `sync` → `thread` (one mutex provider) — which also retired the long-standing
  `thread_create`/`thread_join` baseline warnings.
- Builder stamp + `takumi_version()` → 0.9.2.
- Roadmap: source download → Completed.

### Fixed

- **Download cap**: the initial `max_response_bytes` of 512 MiB made every
  sandhi fetch fail (it pre-allocates the cap; ≳256 MiB exhausts the
  allocator). Lowered to **128 MiB**, found during live loopback bring-up.

### Notes

- Verified end-to-end over a loopback HTTP server (the harness). External-host
  fetches additionally need the environment to permit the binary's raw outbound
  TCP. Response cap is 128 MiB (in-memory); streaming large sources is future
  work.

## [0.9.1] - 2026-06-17

Build execution — the keystone. takumi can now run a recipe's `[build]` steps
into a fake-root and package the result into a `.ark`. It's also the heaviest
pre-v1 security surface, so the design leads with a deliberate invariant:
**the whole build runs unprivileged and installs only into a DESTDIR fake-root
— no root, no setuid helper** (see [ADR 0005](docs/adr/0005-build-execution.md)).
756 tests (was 733).

### Added

- **`src/build.cyr` — build executor.** `exec_build(ctx, started)` runs the six
  phases (pre_build → configure → make → check → install → post_install),
  skipping empty steps, advancing `BuildStatus`, **fail-closed** (stops on the
  first non-zero exit; never packages a partial fake-root), and returns a
  `BuildLogEntry` (COMPLETE or FAILED + phase/exit-code). Steps run via
  `/bin/sh -c` (`exec_vec`, stdout/stderr inherited) with a single-quoted env
  prelude (`PKG`/`DESTDIR` = fake-root, `CFLAGS`/`LDFLAGS` from hardening,
  `MAKEFLAGS=-j1`, `LC_ALL=C`, `umask 022`).
- **`stage_build_dirs`** — lays out `build_root/<pkg>/{src,build,pkg}` and
  empties the fake-root before a build.
- **CLI `build --execute` / `-x`** — default `build <dir>` stays a dry-run plan
  (exit 2); execute mode builds each recipe in topo order and packages
  `BS_COMPLETE` results into an unsigned `.ark`. Recipes whose source isn't
  staged (download deferred) are skipped, not failed; a failed build stops the
  run. Local meta-packages build + package trivially.
- Tests: hermetic build-execution group (trivial shell steps) — success
  populates the fake-root, a failing step is fail-closed with a phase/exit
  message, all-empty meta completes, empty middle steps skip; and a completed
  build chains `create_file_list → create_ark_manifest → ark_write → ark_read`.
  Integration harness gains a `build --execute` case that produces a real `.ark`
  for the local fixture.
- [ADR 0005](docs/adr/0005-build-execution.md) — build-execution security model.

### Changed

- Builder stamp + `takumi_version()` → 0.9.1.
- Roadmap: build execution → Completed (with the no-download caveat and the
  deferred build-sandbox noted).

## [0.9.0] - 2026-06-17

Opens the 0.9.x arc. The planned first step — integration tests + CI — was
built and immediately surfaced a real gap: takumi's CLI parsed only 434 of the
563 real zugot recipes because its source model was URL-only. So 0.9.0
**expands the recipe source model** to the three shapes zugot actually uses,
then ships the **integration harness + full CI** that validates the result.
**All 563 recipes now parse** (539 fully validate; the 24 non-validating ones
carry placeholder empty `sha256` and are correctly rejected). 733 tests
(was 712).

### Added

- **Recipe source kinds** (`src/recipe.cyr`, `src/parse.cyr`, `src/validate.cyr`):
  `SourceSpec` gains a `kind` tag —
  - `url` + `sha256` (existing),
  - `github_release = "owner/repo"` + `release_asset` + `sha256`,
  - `local = true` (meta/alias packages, no upstream source).

  New constructors `src_new_github`/`src_new_local` (legacy `src_new` unchanged
  → URL kind); parser branches by shape; validator checks per kind (URL: https
  + sha256; GitHub: `owner/repo` + asset + sha256; local: none). Resolving a
  `github_release` to an asset URL and downloading remain deferred to the
  network item; see [ADR 0004](docs/adr/0004-recipe-source-model.md).
- **Integration harness** `scripts/integration.sh` — builds the binary and
  drives the real CLI over vendored real-recipe fixtures
  (`tests/fixtures/recipes/`: a url lib, a github recipe, a local meta-package)
  asserting exit codes for `version`/`help`/`validate`/`list`/`order`/`build`,
  plus an invalid fixture (exit 1). Optionally sweeps the full zugot corpus
  when present (baseline-gated at 539/563), skipped in CI.
- **CI gates** (`.github/workflows/ci.yml`): the build job now also runs
  `fmt --check`, `lint`, the test suite, the fuzz harness, a benchmark smoke
  run, and the integration harness (was build + docs only).
- Tests: SourceSpec kind roundtrips, parser cases (github/local/missing-asset),
  validator cases (local ok, github ok, bad `owner/repo`, missing asset).
- [ADR 0004](docs/adr/0004-recipe-source-model.md) — the source model and the
  parse-vs-fetch split.

### Changed

- Builder stamp + `takumi_version()` → 0.9.0.
- Roadmap: integration tests + CI and the source-model expansion → Completed;
  corpus baseline (563 parse / 539 validate) recorded.

## [0.8.5] - 2026-06-17

`.tar.xz` and `.tar.bz2` source extraction — the codec gap from 0.8.3 is
closed now that stdlib `sankoch` 2.4.x ships xz/bzip2 (bundled in cyrius
6.2.16). 712 tests (was 700), all passing.

### Added

- **`.tar.xz` and `.tar.bz2` extraction** in `extract_archive`
  (`src/source.cyr`): magic sniff for xz (`FD 37 7A 58 5A 00`) and bzip2
  (`BZh`), decode via sankoch `decompress(FORMAT_XZ|FORMAT_BZIP2, ...)`. xz/bz2
  carry no reliable uncompressed-size header, so the output buffer grows on a
  buffer-too-small return (8× estimate, doubling, capped at 512 MiB);
  corrupt/unsupported data fails fast as `SRC_ERR_DECOMPRESS`. The gzip path
  keeps its exact ISIZE-sized decode.
- Tests: `.tar.xz` and `.tar.bz2` roundtrip (built in-test via sankoch
  `xz_compress`/`bzip2_compress` → extract → verify contents), plus a
  corrupt-xz rejection (decode fails, no crash).
- Benchmark `extract_tar_xz_10x400`: **471 µs** (xz container + LZMA2 decode +
  grow-retry + parse + write), alongside `extract_tar_gz_10x400` (438 µs).

### Changed

- Toolchain pin **6.2.14 → 6.2.16**; vendored `lib/` re-synced (brings sankoch
  2.4.3 with xz/bzip2 de/encode).
- `SrcErr.SRC_ERR_GUNZIP` renamed to **`SRC_ERR_DECOMPRESS`** (now covers
  gzip/xz/bzip2 decode failures); discriminant unchanged.
- Builder stamp + `takumi_version()` → 0.8.5.
- [ADR 0002](docs/adr/0002-source-extraction-safety.md) amended: `.tar.xz`/
  `.tar.bz2` are now supported (was a documented limitation).
- Roadmap: `.tar.xz`/`.tar.bz2` extraction moved to Completed.

## [0.8.4] - 2026-06-16

The CLI entry point — `src/main.cyr` is no longer a stub. takumi is now a
runnable tool, which unblocks the 0.9.x integration-test and CI items. 700
tests (was 680), all passing.

### Added

- **`src/cli.cyr` — command-line surface** with `cli_dispatch(args)` and a
  subcommand set:
  - `validate <recipe.cyml>...` — parse + validate each recipe; prints
    errors/warnings (exit 0 all valid, 1 any invalid/parse-fail).
  - `list <dir>` — print `name  version` per recipe, sorted.
  - `order <dir>` — print the topological build order.
  - `build <dir>` — **dry-run**: validate all, resolve order, print the plan,
    then report that execution (configure/make/install) is a 0.9.x feature
    (exit 2).
  - `version`, `help` / `-h` / `--help` / no-args usage.
- **`main.cyr`** now marshals `argv` (via `args_init`/`argc`/`argv`) into a vec
  and calls `cli_dispatch`, exiting with its return code.
- Exit-code convention (0 ok / 1 operational error / 2 usage or
  not-implemented) and the `cli_dispatch` testability split are recorded in
  [ADR 0003](docs/adr/0003-cli-surface.md).
- Tests: a `cli` group asserting exit codes via `cli_dispatch` with synthetic
  arg vecs (version/help/usage/unknown/missing-arg) and `cmd_*` against `.cyml`
  fixtures (valid→0, malformed→1, missing dir→1, list/order/build over a
  2-recipe chain).

### Changed

- `src/main.cyr` no longer prints `"takumi ready"`; it dispatches the CLI.
- Builder stamp → `takumi/0.8.4`; new `takumi_version()` in `src/cli.cyr` joins
  the version-sync set (`VERSION` / `cyrius.cyml` / builder stamp).
- Roadmap: `main.cyr` CLI entry point moved to Completed; integration tests +
  CI noted as unblocked.

## [0.8.3] - 2026-06-16

Source integrity & file fidelity — more 0.9.x I/O work pulled into the 0.8.x
arc to settle the input/extraction security surface before the pre-v1 audit.
680 tests (was 603), all passing; benches green.

### Added

- **Symlink classification in the fake-root walk** (`src/package.cyr`): the
  walker now `lstat`s every entry first, so a symlink is recorded as
  `ARK_FT_SYMLINK` with its `readlink` target and is **never followed** —
  `is_dir` (which resolves links) only runs on non-links. Closes the prior
  bite's gap where a symlinked directory was walked at its target (cycle risk),
  and makes `.ark` archives record links faithfully.
- **`.tar` / `.tar.gz` extractor** (`src/source.cyr`):
  `extract_archive(archive_path, dest_dir)` — gzip sniff + ISIZE-sized gunzip
  (stdlib `sankoch`), ustar parse with header-checksum validation, and a
  **fail-closed path-traversal guard** (rejects `..`, absolute paths,
  NUL/control/backslash, and symlink targets that escape the destination;
  unsupported typeflags abort rather than risk mis-extraction). 512 MiB cap.
  Format/guard model in [ADR 0002](docs/adr/0002-source-extraction-safety.md).
  `.tar.xz`/`.tar.bz2` are rejected — no xz/bzip2 codec in the stdlib yet.
- **Source-hash verification** (`src/source.cyr`):
  `verify_source_hash(path, expected_sha256)` — streamed SHA-256 compared to
  the recipe's `source.sha256`, to run before extraction.
- Tests: symlink classification (symlinked dir not recursed), extractor
  pure-helper units, positive extraction (regular/dir/symlink, empty file,
  multi-block file, prefix+name, `.tar.gz`, 10×400 archive, empty archive), and
  the malicious set (`../escape`, `a/../b`, `/etc/x`, absolute/escaping symlink
  targets, unsupported typeflag, bad checksum, truncated, bad magic) — each
  asserting the specific `SRC_ERR_*` and that no out-of-root artifact is
  written.
- Benchmarks: `extract_tar_gz_10x400` **449 µs** (gunzip + parse + guard +
  write for a 10-file archive) and `verify_source_hash_64k` **205 µs**.
- [ADR 0002](docs/adr/0002-source-extraction-safety.md) — source extraction
  safety.

### Changed

- Toolchain pin **6.2.12 → 6.2.14**; vendored `lib/` re-synced from the 6.2.14
  snapshot (`cyrius lib sync`), clearing the pin-drift warning.
- Builder stamp → `takumi/0.8.3`.
- Roadmap: symlink classification, `.tar`/`.tar.gz` extraction, and source
  verification moved to Completed; remaining 0.9.x I/O (network download,
  build execution, patch application, `.tar.xz`/`.tar.bz2`) re-scoped with the
  xz/bz2 codec gap noted.

## [0.8.2] - 2026-06-16

The `.ark` on-disk package format — pulled from the 0.9.x roadmap into the
0.8.x arc to settle artifact integrity before the pre-v1 security audit.
takumi can now serialize a built package to a reproducible, compressed,
signed `.ark` file (and read one back to verify it). 603 tests (was 543),
all passing.

### Added

- **`.ark` v1 writer + reader** (`src/ark_format.cyr`):
  `ark_write(manifest, entries, fake_root, out_path, signing_seed)` and
  `ark_read(path, max_len)`. Format: little-endian header (magic + version
  + flags), TOML-text manifest, uncompressed file index, DEFLATE data
  section, SHA-256 root hash, trailing ed25519 signature. Specified in
  [ADR 0001](docs/adr/0001-ark-binary-format.md).
- **Manifest embedded as TOML**, parsed back via stdlib `bayan`. Symmetric,
  self-contained escaping (`\`, `"`, newline, tab, CR) — takumi escapes on
  write and un-escapes on read (bayan delimits but does not un-escape).
- **Data-section compression** via stdlib `sankoch` DEFLATE at a pinned
  level (6), recorded in the header and asserted on read. Manifest + index
  stay uncompressed so a reader gets metadata without inflating payloads.
- **Package signing** via sigil 3.8.0 ed25519: the SHA-256 root hash is
  signed with a deterministic key; the public key is embedded and verified
  on read.
- **Integrity verification on read**: `ark_read` recomputes the root hash,
  verifies the signature, and re-checks every per-file SHA-256; any
  mismatch returns failure.
- Tests: signed/unsigned roundtrip, byte-for-byte reproducibility
  (same inputs built twice → identical bytes), tamper detection, empty
  package, and symlink/directory entries.
- Benchmark `ark_write_26_files_signed`: **2.71 ms** for the 26-file
  fixture (read payloads + DEFLATE + SHA-256 root + ed25519 sign + write),
  measured alongside `create_file_list_26_files` (422 µs) and `sha256_1mb`
  (3.13 ms).
- `docs/adr/` tree established, starting with ADR 0001 (`.ark` format).

### Changed

- `[deps] stdlib` gains `sankoch` (DEFLATE) and `sync` (its mutex
  dependency). Both vendored from the 6.2.12 snapshot.
- Builder stamp → `takumi/0.8.2`; `main` documented; reproducibility now
  depends on the pinned `sankoch`/`sigil` versions (`cyrius.lock`).
- Roadmap: `.ark` archive creation and package signing moved to Completed;
  backlog re-labelled 0.9.x; v1.0 criterion #7 updated from the Rust-era
  `cargo clippy`/`cargo audit` wording to the Cyrius gates + security audit.

## [0.8.1] - 2026-06-16

Toolchain and dependency refresh. No source-level behavior change —
all 543 tests pass and benchmarks hold at parity (`parse_full_recipe`
36 µs, `resolve_build_order_300` 444 µs, `create_file_list_26_files`
412 µs, `sha256_1mb` 3.81 ms on this host). The headline change is the
CYML/TOML/bigint parser migration: the Cyrius standard library absorbed
takumi's recipe-parsing primitives into `bayan`, so the locally
vendored copies are retired in favor of the upstream module.

### Changed

- **Toolchain**: pinned Cyrius bumped **5.5.23 → 6.2.12** (`cyrius.cyml`).
- **CYML/TOML parsing now comes from stdlib `bayan`**: `cyml_parse`,
  `cyml_doc_header`/`cyml_doc_header_len`, `toml_parse`, `toml_get`,
  `toml_section_name`/`toml_section_pairs` (and the 256-bit integer
  helpers they relied on) are now provided by `lib/bayan.cyr`. The
  function names and arities are unchanged, so `src/parse.cyr` is
  untouched. This matches ark and nous, which already consume `bayan`.
- **Vendored stdlib refreshed to the 6.2.12 snapshot** (`lib/*.cyr`).
  The 6.x stdlib split slice subscripting into `lib/slice.cyr`, which
  `agnosys` now requires; `slice` is added to the `[deps] stdlib` list
  ahead of the modules that pull `agnosys`.
- **`sigil` dependency 2.9.0 → 3.8.0** (`cyrius.cyml [deps.sigil]`).
  `lib/sigil.cyr` remains a symlink to the sibling `../sigil/dist`
  bundle, which is at 3.8.0.
- **Builder stamp**: `ArkManifest.builder` is now `takumi/0.8.1`
  (`src/package.cyr`).

### Added

- `[deps] stdlib` gains `slice`, `process`, `bayan`, `random`, and
  `thread_local` — required by the refreshed `agnosys`/`sigil` bundles
  and the `bayan` parser. Vendored into `lib/` from the 6.2.12 snapshot.

### Removed

- `lib/cyml.cyr`, `lib/toml.cyr`, and `lib/bigint.cyr` — superseded by
  the stdlib `bayan` module. Their `cyml`/`toml`/`bigint` entries are
  dropped from the `[deps] stdlib` list.

## [0.8.0] - 2026-04-21

Full rewrite from Rust to Cyrius. Version jumped from the pre-release
0.1.0 scaffold directly to 0.8.0 to synchronize with
[ark](https://github.com/MacCracken/ark) 0.8.0 and align cadence across
the AGNOS package-manager stack. This release reaches **in-memory
parity with the 0.1.0 Rust scaffold** — every type, pure function, and
benchmark has a Cyrius counterpart (see [benchmarks-rust-v-cyrius.md](benchmarks-rust-v-cyrius.md)
for measured numbers). I/O (download / extract / build / archive /
sign) and the CLI entry point remain in the 0.9.x roadmap.

543 tests, 0 failures, 11 benchmarks at parity with the Rust scaffold.
Nine source files, ~1100 lines of Cyrius.

### Breaking

- **Language**: implementation switched from Rust to Cyrius (toolchain
  pinned to 5.5.23). Consumers no longer depend on takumi as a Rust
  crate; integration is via Cyrius `include "src/<module>.cyr"` under a
  project pulling the 5.5.23+ toolchain and the `sigil` 2.9.0 dep.
- **Recipe format**: TOML → CYML (TOML header above `---`, markdown
  body below, parsed zero-copy via `lib/cyml.cyr`). `.toml` recipe
  files in [zugot](https://github.com/MacCracken/zugot) will be renamed
  to `.cyml` alongside this release. A single recipe file now carries
  both the structured fields and the maintainer prose (build notes,
  upgrade guidance) that previously lived in a sibling doc.
- **Public API**: Rust `Vec<String>` / `HashMap<String, _>` /
  `Result<_, _>` signatures replaced with Cyrius `vec_*` / `map_*` /
  tagged-`Result` (`lib/tagged.cyr`). Every recipe string value is a
  cstring; enum discriminants are fixed integer values stable across
  versions (do not renumber).
- **Name validation**: narrowed from Rust's `char::is_alphanumeric`
  (Unicode) to ASCII-only. The Rust impl would have admitted Cyrillic
  `а` as distinct from Latin `a`, enabling homoglyph collisions; the
  port rejects non-ASCII package and dependency names outright.
- **`validate_recipe` semantics**: accumulates every error and every
  warning in a single pass (`ValidateResult { errors, warnings }`)
  rather than short-circuiting via `bail!` at the first fatal. Within
  one entity (a name, a version, a given dep) we still stop at the
  first issue to avoid duplicate messages.
- **`ArkManifest` construction**: zero-init + chained setters
  (`man_alloc()` + `man_set_*`) instead of a single 13-arg
  constructor. Cyrius 5.5.23's direct `fn` declarations corrupt middle
  arg positions past a 9-arg threshold; the setter pattern matches
  ark's vendored sigil `trust_policy` convention.
- **Builder stamp**: `ArkManifest.builder` now records
  `"takumi/0.8.0"`. Pre-0.8 manifests stamp `"takumi/0.1.0"`; consumers
  that diff builder strings should accept both.

### Added

- `src/types.cyr` — `HardeningFlag`, `ArkFileType`, `BuildStatus`
  enums. Stable integer discriminants, canonical lowercase name
  conversions, `hf_from_cstr` accepting Rust-style snake/kebab-case
  aliases (`full_relro`, `full-relro`, `stack_protector`, …).
  Payload-carrying Rust variants (`Symlink(String)`, `Failed(String)`)
  become tag-only; the payload lives on the owning struct.
- `src/validate.cyr` — nine ASCII-only predicates (`byte_is_digit`,
  `byte_is_alpha`, `byte_is_lower_hex`, `byte_is_allowed_name_char`,
  `name_contains_unsafe`, `name_has_only_allowed_chars`,
  `url_has_valid_scheme`, `sha256_is_lowercase_hex64`,
  `version_has_multiple_parts`) plus the `validate_recipe(recipe) →
  ValidateResult` orchestrator.
- `src/topo.cyr` — Kahn's topological sort with deterministic
  lex-ascending tiebreaker. `resolve_build_order(packages, adj_map)`
  returns `Ok(vec)` or `Err(TOPO_ERR_CYCLE)`; `cycle_members(packages,
  order)` recovers the cycle participants after a failed resolve.
  Local helpers `cstr_cmp`, `vec_insert_sorted_cstr`, `vec_reverse`,
  `cstr_vec_contains` kept inline pending a second consumer.
- `src/flags.cyr` — CFLAGS / LDFLAGS assembly from `HardeningFlag`
  vecs. Rust's insertion-order + compiler/linker-only filtering +
  FullRelro-dedup rules preserved exactly (dedup holds in every
  ordering). `cstr_join_spaces` mirrors Rust's `Vec::join(" ")`.
- `src/recipe.cyr` — parsed-recipe layout: `PackageMetadata`,
  `SourceSpec`, `DependencySpec`, `BuildSteps`, `SecurityFlags`, plus
  the aggregate `BuildRecipe`. Offset-enum + `alloc` + `load64`/
  `store64` convention matching the rest of the Cyrius stdlib (only
  `Str` in the entire stdlib uses the `struct` keyword).
- `src/parse.cyr` — CYML recipe parser. `recipe_parse_str(data, len)`
  and `recipe_parse_file(path)` return a `BuildRecipe` pointer or `0`
  on failure. All values copied out of the parse buffer as fresh
  cstring allocations so callers may discard the input buffer after
  parsing. `_cyml_header_normalize` promotes `[section]` →
  `[[section]]` at line starts so `lib/toml.cyr`'s vidya-shaped
  (arrays-of-tables only) parser can process plain-table recipes
  without touching bracketed content inside string values.
- `src/ark.cyr` — layout for `.ark` output: `ArkManifest` (13 fields),
  `ArkFileEntry` (5 fields — the Rust `ArkFileType::Symlink(String)`
  inline payload becomes a neighbor `symlink_target` field), and
  `ArkPackage` (the outer container: manifest, signature, files,
  data_hash — signature is a hex Ed25519 string so the struct stays
  in cstring-land). Convenience constructors `afe_regular`,
  `afe_directory`, `afe_symlink`, `afe_config`.
- `src/engine.cyr` — remaining non-layout items from the Rust scaffold.
  - `BuildContext` (recipe + source_dir + build_dir + package_dir +
    output_dir + arch) — runtime directory layout for one package build.
  - `BuildLogEntry` (package + status + started_at + completed_at +
    duration_secs + fail_msg) — timestamped log line. `completed_at`
    and `duration_secs` are `0` when None; `fail_msg` carries the
    payload-promoted message for `BS_FAILED` entries.
  - `TakumiBuildSystem` — the stateful engine container owning
    `loaded_recipes` (cstr-keyed map of `BuildRecipe`) and `build_log`
    (vec of `BuildLogEntry`).
  - `tbs_load_all_recipes(sys)` — recursively scans the engine's
    `recipes_dir` for `.cyml` files and populates the recipe map.
    Non-`.cyml` files and unparseable recipes are silently skipped,
    matching the Rust `warn!` + continue behavior.
- `src/package.cyr` — fake-root walker + SHA-256 hasher + manifest
  composer:
  - `_hash_and_size(path)` reads each file once in 4 KiB chunks
    (matching sigil's `hash_file` stride), returning `{hex, size}`
    so no second `stat` syscall is needed.
  - `_walk` recurses via `lib/fs.cyr` `dir_list` + `is_dir`; emits an
    entry for every directory and every regular file.
  - `_ark_type_for(rel)` classifies `/etc/*` as `ARK_FT_CONFIG`.
  - `_afe_sort` insertion-sorts by path via `cstr_cmp` for
    deterministic manifest output.
  - `create_file_list(package_dir)` + `sum_installed_size(entries)`.
  - `create_ark_manifest(recipe, entries, default_arch_cstr,
    build_date_secs)` composes a fully populated `ArkManifest`;
    `build_date_secs` is a parameter (not an internal
    `clock_epoch_secs()` call) so tests stay deterministic.
- 543-assertion test suite in `tests/takumi.tcyr`. Includes two
  real-filesystem integration tests: the walker test builds a tree
  under `/tmp/takumi-b6b-test/` with `sys_mkdir` + `file_write_all`,
  walks it, checks ordering, file-type classification, sizes, and
  verifies every walker hash against a direct `sigil::sha256_hex`
  call on the same bytes; the engine test writes two `.cyml` files
  plus a non-`.cyml` junk file to `/tmp/takumi-engine-test/`,
  scans via `tbs_load_all_recipes`, and confirms only the `.cyml`
  files register.
- `tests/takumi.bcyr` — 11 benchmarks mirroring `rust-old/benches/
  takumi_bench.rs`. See [benchmarks-rust-v-cyrius.md](benchmarks-rust-v-cyrius.md) for the full
  parity table; the Rust `manifest_json_roundtrip` bench is
  dropped (no serde in the port — equivalent path is the
  `man_alloc` + setter sequence, O(13) and covered by
  `validate_recipe` timings).

### Performance (measured vs. rust-old baseline)

All runs on the same x86_64 Linux host. Full table in
[benchmarks-rust-v-cyrius.md](benchmarks-rust-v-cyrius.md). Summary:

| Benchmark                       | Rust   | Cyrius  | Cyrius / Rust |
|---------------------------------|--------|---------|---------------|
| `parse_full_recipe`             | 16.7 µs |   29 µs | 1.74×         |
| `resolve_build_order_300`       |  134 µs |  540 µs | 4.03×         |
| `create_file_list_26_files`     |  219 µs |  481 µs | 2.20×         |
| `sha256_1mb`                    |  516 µs | 67.26 ms | **130×**     |

- The 2–4× ratios on parse / topo / file-walk reflect an unoptimized
  first port and are acceptable for the takumi workload (tens of
  recipes, hundreds of files per recipe — absolute times stay in the
  single-digit milliseconds).
- **SHA-256 is ~130× slower.** `lib/sigil.cyr` ships a portable
  Cyrius SHA-256; Rust's `sha2` crate uses hand-vectorized
  assembly with SHA-NI / AVX2 intrinsics. Closing this gap is an
  upstream-sigil item, not a takumi concern.
- `scripts/bench-history.sh` rewritten for Cyrius: builds
  `tests/takumi.bcyr`, runs it, and appends a per-bench CSV row to
  `bench-history.csv` for tracking across commits.

### Changed

- `VERSION` bumped from `0.1.0` to `0.8.0`. Mirrored in
  `cyrius.cyml` and in the `ArkManifest.builder` stamp in
  `src/package.cyr`.
- Documentation rewritten for the CYML format and the Cyrius
  implementation: `README.md` example now shows a full `.cyml` with
  TOML header + markdown body; `docs/architecture/overview.md`
  documents the `.cyml → cyml_parse → toml_parse → BuildRecipe`
  pipeline; `CLAUDE.md` cleanliness commands swapped from
  `cargo fmt/clippy/audit/deny/doc` to
  `cyrius fmt/lint/vet/deny/doc`, and the "key principles" section
  now references Cyrius invariants (stable enum discriminants,
  `alloc_init()` discipline, no aborts from library code) rather
  than `#[non_exhaustive]` / `#[must_use]` / serde.

### Infrastructure

- `cyrius.cyml` toolchain pinned to released tag **5.5.23** (never a
  dev version — matches the ecosystem-wide rule in the migration
  strategy).
- Stdlib `[deps]` list: `string fmt alloc vec str syscalls io args
  assert hashmap tagged cyml toml fs freelist bigint ct keccak chrono`
  — every transitive dep sigil needs.
- `[deps.sigil]` pinned to **2.9.0** (matches cyrius 5.5.23's own
  sigil pin) with `path = "../sigil"` local-checkout hint.
- `.github/workflows/ci.yml` and `release.yml` scaffolded by
  `cyrius port`. End-to-end CI validation deferred until the CLI
  entry point lands in 0.9.x.

### Fixed (vs. Rust scaffold latent issues)

- Unicode-aware name validation could admit homoglyph collisions
  (Cyrillic `а` vs Latin `a`). The port's ASCII-only check rejects
  these.
- Rust `validate_recipe` forced recipe authors to re-run validation
  after each fix; the port surfaces every error and every warning
  at once.

## [0.1.0] - Unreleased (superseded by 0.8.0)

Initial Rust scaffold. Never tagged; frozen in `rust-old/` as the
authoritative reference until the Cyrius port reaches full feature
parity.

### Added

- Core recipe types: `BuildRecipe`, `PackageMetadata`, `SourceSpec`,
  `DependencySpec`, `BuildSteps`, `SecurityFlags`, `HardeningFlag`.
- `.ark` output types: `ArkPackage`, `ArkManifest`, `ArkFileEntry`,
  `ArkFileType`.
- Build context and status: `BuildContext`, `BuildStatus`,
  `BuildLogEntry`.
- `TakumiBuildSystem` engine with single + recursive recipe loading,
  validation, topological sort, CFLAGS/LDFLAGS generation, `.ark`
  manifest creation, and symlink-safe directory walking.
- `#[non_exhaustive]` on all public enums; `#[must_use]` on all pure
  functions; serde `Serialize`/`Deserialize` on every public type.
- 74 unit tests including serde roundtrip tests.
- Criterion benchmark suite (12 benchmarks) with `bench-history.sh`.

### Performance (Rust baseline, archived for future comparison)

- `resolve_build_order_300`: 134 µs (HashSet optimization: −49% vs
  naive `Vec::contains` — 300-package chain 265 → 134 µs).
- `parse_full_recipe`: 16.7 µs.
- `create_file_list_26_files`: 219 µs (lookup-table byte-to-hex
  encoding for `hex_sha256` contributed −11%).
- `sha256_1mb`: 516 µs.
