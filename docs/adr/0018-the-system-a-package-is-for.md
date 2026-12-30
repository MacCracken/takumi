# 0018 — The system a package is for

- **Status**: accepted (takumi 1.2.0)
- **Date**: 2026-12-30
- **See also**: ark ADR 0006 (ark 1.6.0; which packages ark refuses), zugot ADR 0007 (which section a recipe uses)

## Context

A program for Linux does not run on AGNOS, nor the other way round. Both are ELF files for x86_64, so
`arch` does not tell them apart, and nothing else in a recipe or a package did. zugot's recipes said it
in a comment. So one recipe could make a package for one system only, ark could not see that a package
was for the wrong one, and an image of AGNOS could not be made from packages.

## Decision

**A recipe has a source for each system.** `[source]` is for Linux, as it always was. `[source.agnos]`
is for AGNOS and takes the same keys. A recipe has one of them, or both. Everything else in it holds
for both. A third section, `[source.<anything else>]`, is an error, so a slip in the name is not passed over.

**`takumi build <dir> --system agnos` builds for AGNOS**, from the recipes that have a source for it.
The others are left out, and named. Without the option it builds for Linux. If no recipe is left, it
fails.

**The package says which.** The manifest has a key `system`: `"linux"`, `"agnos"`, or `"any"` for a
recipe with `arch = "any"`, whose one source fits every system.

**The build steps are told**, in `TAKUMI_SYSTEM`, with the same three names. Most need not look: `install -Dm755
puka* $PKG/usr/bin/puka` fits `puka` and `puka-agnos`. kriya builds both from one source, and owl's
tarball has both programs in it.

**The two sets of packages lie apart**: `out/` for Linux, `out-agnos/` for AGNOS. A package's file name
does not say its system, because ark's cache expects `<name>-<version>.ark`.

## Why not otherwise

- **A second recipe for AGNOS** would repeat everything but two lines, and the two would drift. Both would also
  need the same name, because that is what a dependency asks for.
- **`arch = "x86_64-agnos"`** would put two facts in one field, and every reader of `arch` would have to
  learn to take them apart.
- **Reading the system from the program** does not work: both are plain static ELF files.
- **`[source.linux]` as well**: 580 recipes say `[source]`, and it has always meant Linux.

## Consequences

- The `.ark` format is still version 2. A reader passes over a key that it does not know: ark 1.5.5
  installs these packages as before, without looking at the system.
- A package from takumi 1.1.7 or earlier does not have the key. It means "does not say", not "Linux".
- The bytes of every package change, by this one line.
- `[depends]` is one list for both systems. No recipe needs two so far: the programs for AGNOS are static.
- takumi itself still runs on Linux only. This is about what it builds, not where.
