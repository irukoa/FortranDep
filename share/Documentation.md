# FortranDep

Generates `make`-compatible dependency rules for Fortran source files, similarly to what `gcc -MMD` provides for C/C++.

## Usage

```
FortranDep [-p] [-d] [-l] [-h] <file> [GccArgs]
```

### Options

- `-p`: Add phony targets for each `#include` dependency. This avoids `make` errors if included files are removed without updating dependencies.
- `-d`: Add a dependency target for the source file (depends on the source and all included files).
- `-l`: Enable lax mode (object files depend on program units defined within them).
- `-h`: Print this help and exit.
- `GccArgs`: list of arguments to pass to `gcc`. Applied when preprocessing.

## Source

See the project's [repository](https://github.com/irukoa/FortranDep).

## Supported constructs

- Fortran `use` statements (module dependencies).
- Fortran `module`/`submodule` tracking.
- CPP `#include` directives (recursive). Ownership model: all targets in the file depend on all included files.
- GNU Fortran style submodule dependencies (`submodule (a) b` depends on `a.smod`).

## Not supported

- Fortran `include` statements (F77-style).
- Fixed form Fortran.
- Intel Fortran style submodule dependencies (`submodule (a) b` will not depend on `a.mod`).

## Notes

Dependencies may be over-approximated when multiple program units are present in a single file. See `README.md` for details.
