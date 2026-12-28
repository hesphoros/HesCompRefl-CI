# HesCompRefl CI

This public repository runs the HesCompRefl validation workflow on GitHub-hosted
Windows, Linux, and macOS runners.

The source repository remains private at
`https://github.com/hesphoros/HesCompRefl`. The workflow checks out that repository
with the encrypted `HES_COMP_REFL_TOKEN` Actions secret. The token is never written
to the repository or printed by the workflow.

The workflow runs for a `repository_dispatch` event from HesCompRefl, on a weekly
schedule, and through manual dispatch. It builds the C++23 explicit backend with
the aggregate adapter enabled, runs the reflection tests and examples, and uploads
CMake and CTest diagnostics when a job fails.

Windows runs the core positive tests with examples and compile-failure regression
cases disabled because several examples use
compiler-specific NTTP and constrained-template behavior that MSVC 14.52 does not
implement consistently. Linux and macOS build the examples and compile-failure
regressions as part of the matrix.

## Required secret

Configure this repository secret before running the workflow.

```text
HES_COMP_REFL_TOKEN
```

The token needs read access to the private HesCompRefl repository. CI does not need
the source repository's reference or documentation submodules to build and test the
project. A repository-scoped token with Actions workflow access is recommended.
Rotate it through GitHub when its scope or lifetime changes.

The private repository sends its exact commit SHA in the dispatch payload. Manual
and scheduled runs use the private repository `main` branch.
