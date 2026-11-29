# VPS CI

The repository-scoped `r1cco-ci` registration runs the scheduled and manually dispatched profile refresh. It renders the current profile panels and commits changes to `main` through the refresh workflow. Trusted pull requests exercise the same renderer with read-only permissions. The CI worker has a private filesystem and network namespace on the VPS.
