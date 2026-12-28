# NIL-0192 · Keep NIL Agent metadata out of header search

- **Status:** Implemented
- **Scope:** `exec-nilf-agent`, mounted at `nilagent`

## Context

The split source unit tracks its package version in a file called `version`.
Adding the unit root to the compiler's include path lets that file shadow the
C++ standard library's `<version>` header, which libc++ uses internally.

## Decision

Remove the unit root from the include path. The agent already uses quoted
includes for headers next to its sources. Keep the generated header and
optional X11 headers on their existing include paths.

## Tradeoffs

The component keeps its package layout and builds without compiler-specific
flags. A header moved away from its source will need an explicit path or a
dedicated include directory.

## Verification

Build the `nilagent` CMake target and check that its compile command has no
include entry for the source-unit root. Run the macOS framework builds against
the updated component pin to exercise libc++.
