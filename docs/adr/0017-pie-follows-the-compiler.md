# 0017 — `pie` follows the compiler's default

- **Status**: accepted (takumi 1.1.6)
- **Date**: 2026-12-10
- **Builds on**: [ADR 0005](0005-build-execution.md) (the flags every step gets)

## Context

A recipe's `pie` hardening flag put `-fPIE` into `CFLAGS` and `-pie` into `LDFLAGS`. Those reach every
compile and link of a package, and a package may link shared libraries as well as programs. gcc takes the last
of two conflicting options, and most build systems put the user's flags last:

- `-shared … -pie` links a program. It fails with "undefined reference to `main'".
- `-fPIC … -fPIE` makes code a shared library cannot hold. It fails with "recompile with -fPIC".

libtool drops `-pie` for libraries, so autotools packages mostly worked. CMake, Python's own build and
hand-written Makefiles do not. Of 52 libraries in zugot's `base/`, 7 failed this way, `openssl` and `python` among
them.

## Decision

Ask the compiler. Before the first step that needs to know, takumi runs `cc -E` on `__PIE__`, with the `PATH` a
step gets, and remembers the answer for the run.

| `cc` | `pie` adds |
|---|---|
| makes PIE programs by default | nothing |
| does not | `-fPIE` and `-pie`, as before, and a warning when the run starts |
| is not there, or does not answer | `-fPIE` and `-pie`, as before |

A compiler with the default on knows a program from a shared library, which a flag in `LDFLAGS` cannot. zugot's
gcc has it (`--enable-default-pie`), and so do clang and the gcc of Debian, Ubuntu and Arch.

## Consequences

- A program is position-independent whenever it was before, and shared libraries link.
- What a build gets depends on its compiler a little more than it did. The compiler was part of the result already.
- Where the default is off, packages that link libraries with plain `LDFLAGS` still fail. Failing there is better
  than leaving programs at a fixed address without a word.
- A package that passes `-no-pie` or `-static` itself is not changed by this, and not checked.

## Alternatives considered

- **Never add the flags.** Simple, but a host whose gcc has the default off would quietly make fixed-address
  programs out of recipes that ask for `pie`.
- **A gcc specs file** that adds `-pie` except with `-shared`, which is how Fedora does it. Right on any gcc, but
  its path would be in `CFLAGS`, and Python, Perl and others record those for later use.
- **Remove `pie` from each recipe that breaks.** 410 zugot recipes set it, and the fault is not theirs.
