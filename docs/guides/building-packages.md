# Building packages with takumi

This guide takes you from a CYML recipe to a signed `.ark` package.

## Build the tool

```sh
cyrius build src/main.cyr build/takumi
./build/takumi version
```

## What a recipe is

A recipe is a **CYML** file (`.cyml`): a TOML header (structured metadata) above
an optional `---`, with a markdown body below for prose build notes. takumi
reads only the header. Recipes live in the
[zugot](https://github.com/MacCracken/zugot) repository.

### Recipe anatomy

```toml
[package]
name = "hello"            # required; safe name (letters, digits, - _ .)
version = "2.12.1"        # required
description = "GNU hello" # required
license = "GPL-3.0-only"  # required
groups = ["base"]         # optional
release = 1               # optional (default 1)
arch = "x86_64"           # optional (defaults to the builder arch)

[source]
# Exactly one of three source kinds:
#   1. a direct URL (https only) + its sha256
url = "https://ftp.gnu.org/gnu/hello/hello-2.12.1.tar.gz"
sha256 = "8d99142afd92576f30b0cd7cb42a8dc6809998bc5d607d88761f512e26c7db20"
#   2. a GitHub release:  github_release = "owner/repo"
#                         release_asset  = "name-*-glob.tar.gz"   (sha256 still required)
#   3. a meta/alias package with no upstream:  local = true
# The source can be a tar archive or one plain file, such as a released binary.
patches = ["fix-build.patch"]   # optional; applied with `patch -p1` after extract

[source.agnos]                  # optional; the source for AGNOS (see "Linux and AGNOS")
url = "https://example.com/hello-2.12.1-agnos"
sha256 = "2c26b46b68ffc68ff99b453c1d30413413422d706483bfa0f98a5e886266e7ae"

[depends]
runtime = ["glibc"]       # runtime dependencies
build = ["gcc", "make"]   # build-time dependencies

[build]
# Six shell phases, run in order inside the extracted source root. All optional;
# empty/absent phases are skipped. They are arbitrary /bin/sh — by design.
pre_build   = ""
configure   = "./configure --prefix=/usr"
make        = "make"
check       = "make check"
install     = "make DESTDIR=$PKG install"
post_install = ""

[security]
hardening = ["pie", "fullrelro", "fortify", "stackprotector", "bindnow"]
cflags = "-O2 -pipe"
ldflags = "-Wl,--as-needed"
```

The source kind, name safety, `https://` scheme, and sha256 format are validated
strictly — malformed recipes are rejected early (`takumi validate`). So are the
lists: `groups`, `patches`, `runtime`, `build` and `hardening` are TOML arrays of
names in double or single quotes. One with a comma or a bracket missing is
refused, and so is a string that holds a NUL. `list`, `order` and `build` say so
too, with the path of the recipe, and exit `1`: `order` and `build` print no order
then, and nothing is built.

## The CLI

| Command | What it does |
|---------|--------------|
| `takumi validate <recipe.cyml>...` | Parse + validate; reports errors/warnings. |
| `takumi list <dir>` | List recipes in a directory (`name  version`). |
| `takumi order <dir>` | Print the topological build order for a recipe tree. |
| `takumi build <dir>` | Print the build plan (dry run). |
| `takumi build <dir> --execute` | Run the full pipeline and write `.ark`s. |
| `takumi build <dir> --execute --system agnos` | The same, for AGNOS. |
| `takumi version` / `takumi help` | Version / usage. |

Exit codes: `0` success, `1` operational error (bad input, invalid recipe,
dependency cycle), `2` usage error.

## The build pipeline (`--execute`)

For each package, in dependency order:

```
parse → fetch → verify (sha256) → unpack → patch → build → package (.ark)
```

1. **Fetch** the source over HTTPS (native TLS, no libssl). The artifact is
   **streamed** to disk, so source size is bounded only by disk + a wall-clock
   timeout (no in-memory cap). `local = true` recipes skip this.
2. **Verify** the download against the recipe's `sha256` — a **hard gate**: a
   mismatch aborts the build before anything is unpacked.
3. **Unpack** the source. A tarball (`.tar`, `.tar.gz`, `.tar.xz`, `.tar.bz2`,
   `.tar.zst`; `ustar`, pre-POSIX `v7`, and PAX layouts) is extracted with a
   fail-closed path-traversal guard. Any other single file is copied in as it is
   (see [Plain-file sources](#plain-file-sources)).
4. **Patch** — apply each `source.patches` entry with `patch -p1`, in order,
   inside the extracted root.
5. **Build** — run the `[build]` phases (see below).
6. **Package** — hash + sign the fake-root into a `.ark`.

Outputs land in `/tmp/takumi-build/out/<name>-<version>.ark`, and those for AGNOS in
`/tmp/takumi-build/out-agnos/`. Every character of a version that is not a letter, a digit, `-`
or `_` is a `_` there: `hello-2_12_1.ark`.

## Linux and AGNOS

A program for one does not run on the other, so a package says which it is for, and ark
refuses the wrong one. A recipe has `[source]` for Linux, `[source.agnos]` for AGNOS, or
both, and `--system` chooses:

```toml
[source]
url = "https://github.com/MacCracken/abacus/releases/download/1.2.0/abacus-1.2.0-linux-amd64"
sha256 = "3133b44fde91ce6a9164d23176dba14522d8a0e0e57a63d2f8f0e0d7d24ab9c4"

[source.agnos]
url = "https://github.com/MacCracken/abacus/releases/download/1.2.0/abacus-1.2.0-agnos-amd64"
sha256 = "7cccea27944e699bb3e7d49d5086ab45a96431b540ce76eb0225e0f969074ff2"

[build]
install = "install -Dm755 abacus-*-amd64 $PKG/usr/bin/abacus"     # fits both
```

- A recipe without a source for the chosen system is left out, and takumi names it.
- Where the steps differ, they can read `$TAKUMI_SYSTEM`: `linux`, `agnos`, or `any`.
  `case "$TAKUMI_SYSTEM" in agnos) F=--agnos ;; *) F= ;; esac; cyrius build $F src/main.cyr build/x`
- `arch = "any"` is for a package without programs, such as a library's source. It has one
  source, and its package fits every system.

See [ADR 0018](../adr/0018-the-system-a-package-is-for.md).

## Plain-file sources

A source can be one file rather than an archive: a released binary, a `.pem`, a
vendor's `.run` or `.deb`. After the sha256 check takumi copies it into the
source directory, and build phases start in that directory:

```toml
[source]
url = "https://github.com/MacCracken/kii/releases/download/2.7.0/kii-2.7.0-x86_64-linux"
sha256 = "eb339ca9003e1ea0fee5cba673f0ab3d4a5336400130c7d4483ef7425fd33fa0"

[build]
install = '''
install -Dm755 kii-2.7.0-x86_64-linux $PKG/usr/bin/kii
'''
```

- The file keeps the **name at the end of the URL**, or the matched
  `release_asset`'s name.
- It is mode **0644**. Set the mode you want when you install it.
- The name may hold letters, digits and `. _ - + ~`, and must start with a
  letter, digit or `_`. Otherwise the build fails.
- A file named like an archive, or that starts like one, must unpack as one. A
  damaged tarball fails the build, and so does a `.zip`, which takumi cannot
  unpack. The full rule is in [ADR 0015](../adr/0015-plain-file-sources.md).
- The limit is 2000 MiB. For an archive it applies twice: to the download, and to what
  it unpacks to. A package is held to 2000 MiB of files as well. Both are in memory at
  once while takumi unpacks, so `linux` needs about 1.5 GB.

## The build environment

Build phases run inside the extracted source root (takumi descends into the
tarball's single top-level directory automatically), or beside the file when the
source is a plain file. Before each phase, takumi exports a fixed prelude:

- `PKG` and `DESTDIR` — the **fake-root** to install into. **Install into
  `$PKG`/`$DESTDIR`, never into `/`.** takumi packages exactly what lands here.
- `CFLAGS` / `LDFLAGS` — hardening flags generated from `[security]` plus your
  `cflags`/`ldflags`. `pie` adds none when `cc` makes PIE programs by default
  ([ADR 0017](../adr/0017-pie-follows-the-compiler.md)).
- `MAKEFLAGS=-j1`, `LC_ALL=C`, `umask 022` — reproducibility knobs.

The whole build runs **unprivileged** and writes only into the fake-root — no
root, no setuid helper.

## File modes

The package records the mode of every file and directory as the build left it in
`$PKG`, and ark installs it with that mode. So set it in the `install` step:

```toml
[build]
install = '''
install -Dm755  tool      $PKG/usr/bin/tool
install -Dm644  tool.conf $PKG/etc/tool.conf
install -dm750            $PKG/var/lib/tool
'''
```

- **Setuid and setgid are recorded too** (`install -Dm4755`). ark installs such a
  package only if it is signed by a key the target trusts, or the administrator
  passes `--allow-setuid`.
- The build fails, naming the path, for a setuid or setgid file that its group or
  others can write, a sticky file, a setuid directory, or a file that the build
  user cannot read (such as mode 4111).
- **Owner and group are not recorded.** Files belong to whoever installs them.
- ark leaves the mode of a directory that already exists on the target.
- An ark older than format v2 (1.5.2 and earlier) refuses these packages.

The rules are in [ADR 0016](../adr/0016-file-modes.md).

## The build sandbox

Each build step runs in the sandbox:

- **Network isolation** — the step runs in a fresh network namespace (no
  external connectivity). Sources are already fetched + verified, so builds are
  hermetic: a step cannot fetch un-pinned inputs. Created unprivileged via a user
  namespace; best-effort (where unprivileged user namespaces are unavailable the
  step runs un-isolated, and `build --execute` says so).
- **Filesystem confinement (Landlock)** — the step can read and execute the
  whole system (toolchain, headers, libs) but can only **write** under `/tmp`
  (which holds the build root and `$PKG`/DESTDIR) and `/dev`. So `/usr`, `/etc`,
  `$HOME`, and the rest are read-only to the build — a buggy `install` can't
  escape DESTDIR. Best-effort (reported when unavailable).
- **Wall-clock timeout** — a runaway step is killed (whole process group), so a
  hung build can't wedge the builder.

`build --execute` prints which layers are active. This is hermeticity +
confinement + liveness hardening, not a containment boundary against malicious
recipes (recipes are trusted, sources are sha-pinned).

## Reproducible builds

The `.ark` writer is deterministic. The only otherwise-floating input is the
build timestamp, which honors **`SOURCE_DATE_EPOCH`**
([reproducible-builds.org](https://reproducible-builds.org/docs/source-date-epoch/)):

```sh
SOURCE_DATE_EPOCH=1700000000 takumi build recipes/ --execute
```

The same recipe + sources + `SOURCE_DATE_EPOCH` produce a **byte-identical**
`.ark`, whatever the umask of the user who runs takumi. When `SOURCE_DATE_EPOCH` is unset, the wall-clock time is used.

## Try it

A complete, annotated example is in
[docs/examples/hello](../examples/hello/) — GNU hello with a real patch.
