# 0016 — File modes in the `.ark` (format v2)

- **Status**: accepted (takumi 1.1.5)
- **Date**: 2026-12-10
- **Amends**: [ADR 0001](0001-ark-binary-format.md) (the on-disk format)
- **See also**: ark [ADR 0004](https://github.com/MacCracken/ark/blob/main/docs/adr/0004-file-modes-and-setuid.md)
  (how ark applies modes, and who may install a setuid program)

## Context

`.ark` v1 records no file mode. A recipe can stage `/usr/bin/shakti` at 4755, but the package says
nothing about it. ark created every file 0644, so no program installed from an `.ark` could run, and
shakti lost its setuid bit.

The mode has to:

- be covered by the root hash, and so by the signature;
- not be mistaken for something else by a reader that does not know about it;
- keep builds reproducible.

## Decision

### Format v2: a mode in every index entry

The header's version field becomes 2, and each file-index entry gains a `u16 mode` after `eflags`:

```
v1 entry: u8 type | u8 eflags |           u32 path_len | path | u64 size | …
v2 entry: u8 type | u8 eflags | u16 mode | u32 path_len | path | u64 size | …
```

Everything else is laid out as in v1. The index is inside `[0, R)`, so the root hash covers the mode
and the signature covers the root hash.

takumi always writes v2. Its reader reads both.

| Package | Reader | Result |
|---|---|---|
| v2 | v2 (takumi 1.1.5, ark 1.5.3) | modes are read and applied |
| v1 | v2 | accepted; the mode is *not recorded* (`ARK_MODE_NONE`), and nothing guesses one |
| v2 | v1 (ark ≤ 1.5.2, takumi ≤ 1.1.4) | refused, nothing installed |

### What was compared

**A. A new format version (chosen).** Old readers refuse the package. That costs nothing that worked:
an old ark could not install a runnable program from any `.ark`. The mode sits in the entry it
describes, so it cannot be missing or left over for a path that is not there.

**B. An extra manifest key**, such as `modes = ["4755 /usr/bin/shakti"]`. Old readers ignore it and
install the package. The manifest is hashed and signed, so integrity is the same as A. Rejected:

- An old ark would go on installing programs that cannot run, and still report success.
- It is a second list of paths that can disagree with the index, and each reader has to decide what
  a missing or extra row means.
- ark's parser for inline arrays does not handle an escaped quote, so a path with a `"` in it would
  be read wrongly.

**C. A new `eflags` or header flag bit, still v1.** ADR 0001 says additive changes go behind the
reserved bits. That only works if a reader refuses a bit it does not know, and no v1 reader checks.
One would read the mode as the start of the path length and misparse the rest of the index.
Rejected. v2 readers do refuse unknown bits (below), so C becomes possible for later additions.

### Which bits are allowed

The field holds the twelve permission bits, `07777`. The file type is already in `type`. One rule,
`ark_mode_ok`, is applied by the writer and by both readers:

| Entry | Allowed | Reason |
|---|---|---|
| regular, config | `06777` | sticky means nothing on a file |
| regular, config, with setuid or setgid | and not writable by group or others | anyone who can write the file can choose what runs with its privilege |
| directory | `03777` | setgid and sticky are useful on a directory, and setuid means nothing |
| symlink | `0` | Linux ignores a link's own mode |

A mode outside the rule fails the build ("packaging failed", with the path) instead of being masked,
and makes a reader refuse the package.

takumi records setuid and setgid but does not decide whether they may be installed. The recipe asks,
the signature says who vouches for it, and ark decides.

### v2 readers refuse what they do not know

In a v2 package, an unknown header flag, algorithm, `eflags` bit or file type, or a non-zero
reserved field, makes the package unreadable. v1 packages are read exactly as before.

### Reproducible modes

The mode is now part of the package, so anything that changes a staged mode changes the bytes.
Build steps already run under `umask 022`. takumi itself ran under the operator's umask, and that
reached the package when a step copied an extracted directory into `$PKG`. So the directories that
takumi creates for `src/`, `build/` and `pkg/`, and those it unpacks, are set to 0755 whatever the
umask. A tar entry that records no mode is set to 0644.

## Consequences

- **ark 1.5.3 has to reach users before v2 packages do.** An older one refuses them with "package
  read or verification failed".
- Two bytes per entry.
- An `.ark` still records no owner or group, so a setuid program is setuid to whoever installs it,
  which is root for a system install. A package cannot ask for another user.
- **A file takumi cannot read back now fails the build.** It used to be left out of the package
  without a word. Mode 04111, with no read bit for the owner, is the case that matters here.
- The staged tree under `/tmp/takumi-build` can hold a setuid file owned by the build user. That was
  already so. It is one more reason to build as a throwaway user (ADR 0005).
