# 0015 — Plain-file sources: telling a file from an archive

- **Status**: accepted (takumi 1.1.4)
- **Date**: 2026-12-10
- **Builds on**: [ADR 0002](0002-source-extraction-safety.md) (extraction
  safety), [ADR 0006](0006-source-download.md) (download + the hash gate)

## Context

Many upstreams release the program itself, not a tarball: shakti ships
`shakti-0.7.4-x86_64-linux`. Others release one data file: curl.se ships
`cacert-2026-03-19.pem`. takumi handed every source to `extract_archive`, so
these recipes failed with "source extract failed". Their install steps look for
the file by name in the directory they start in.

Accepting a plain file must not weaken ADR 0002. If "extraction failed" could
come to mean "then it must be a file", a damaged archive would be handed to the
recipe as if it were the program.

## Decision

`unpack_source(path, dest, url)` in `src/source.cyr` runs after
`verify_source_hash`. It decides first and acts once: an extraction that fails is
a failed build, never a reason to try the file route.

**A source is a plain file only if neither its name nor its contents say
"archive".** Either sign sends it to the extractor.

1. **The name.** Any segment of the URL's path ends in an archive or compression
   suffix: `.tar`, `.gz`, `.tgz`, `.xz`, `.txz`, `.bz2`, `.tbz`, `.tbz2`, `.zst`,
   `.tzst`, `.lz`, `.tlz`, `.lzma`, `.lz4`, `.z`, `.zip`, `.7z`, `.rar`. Case is
   ignored. Query, fragment and host are not looked at. Every segment counts,
   because sourceforge serves `…/zip30.tar.gz/download`.
2. **The contents.** One of:
   - the gzip, bzip2, xz or zstd magic that the extractor itself sniffs;
   - `ustar` at offset 257;
   - a valid tar header checksum in the first block (ADR 0008's v7 tars).

| Source | Name says | Contents say | Result |
|---|---|---|---|
| `foo.tar.gz`, intact | archive | archive | extracted |
| `foo.tar.gz`, damaged or cut short, magic included | archive | either | **fails** |
| `foo-linux` that is a gzip damaged past its magic | — | archive | **fails** |
| `foo.tar` cut to under 512 bytes | archive | — | **fails** |
| `foo.zip` | archive | — | **fails**: takumi has no zip support |
| `foo-linux` ELF, `foo.pem`, `foo.deb`, `foo.run` | — | — | placed as a file |

**Placing the file.** It is copied to `<source dir>/<name>`, mode 0644, created
with `O_EXCL`.

- `<name>` is the last segment of the URL that was requested: the recipe's, or
  the `browser_download_url` GitHub gave for the matched asset. Redirects do not
  change it.
- The name must be 1–255 bytes of letters, digits and `. _ - + ~`, starting with
  a letter, digit or `_`. Anything else fails with `SRC_ERR_BAD_NAME`. An asset's
  name comes from GitHub and is not covered by the sha256, so it is untrusted. It
  is refused, not cleaned up, and percent-escapes are never decoded, so `%2F`
  cannot turn into a separator.
- Mode 0644, because a download carries no permission bits. The install step sets
  the mode it wants (`install -Dm4755 …`).
- The size cap (`SRC_MAX_BYTES`, 2000 MiB; 256 until 1.1.5) applies to both routes.

**The source directory is emptied when a build is staged.** It used to survive
from one build to the next. An old `shakti-0.7.3-x86_64-linux` beside the new one
could be the file `find . -name 'shakti-*' | head -1` picks. A `local = true`
recipe keeps its directory, because takumi never fills that one.

**The working directory needs no new rule.** `_build_cwd` descends only into a
single top-level *directory*. With a single file it stays in the source
directory, next to the file.

**Truncated tars.** `_src_extract` now also rejects an uncompressed tar that is
not a whole number of 512-byte blocks. The shared cursor stops quietly at a
partial last block, so a tar cut inside a header used to extract "successfully"
with its later entries missing.

## Consequences

- Recipes that install one released file build without any change. For the
  `github_release` ones this also took a fix to the asset lookup, which had never
  found an asset (see the CHANGELOG).
- `.deb`, `.run`, `.jar` and the like are files to takumi: the recipe unpacks
  them. takumi cannot tell whether one is damaged, so that rests on the sha256 and
  on the tool the recipe runs.
- **What the rule cannot see.** An archive whose name says nothing *and* whose
  first bytes are damaged is placed as a file. Only a recipe that pinned the hash
  of the damaged file can get there, and its install step then finds none of the
  files it expects. Likewise, an uncompressed tar cut exactly between two entries
  still extracts: some tools leave out the end marker, so its absence proves
  nothing.
- A compressed single file (`unifont.pcf.gz`) still fails. takumi would have to
  guess whether the recipe wants it unpacked. No zugot recipe has one.

## Alternatives considered

- **Try to extract, and fall back to a file on `BAD_MAGIC`.** The smallest change,
  and the hole described above: a gzip with a damaged first byte becomes "a file".
- **Contents only.** Accepts that same gzip, and every zip.
- **Name only.** A tarball published under a name with no suffix would be handed
  to the recipe unopened.
- **A recipe field (`extract = false`).** Explicit, and still the right answer if
  a source ever needs to override the rule. It would mean editing every affected
  recipe to state what the file already shows.
