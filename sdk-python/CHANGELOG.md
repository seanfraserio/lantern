# Python SDK changelog

## Planned 0.2.0 (unreleased)

The release PR must bump the package version and date these notes. Until then, the version stays at the already-published 0.1.3 so an unrelated monorepo tag cannot publish 0.2.0.

- Python 3.11 or newer is required. Projects on Python 3.10 must upgrade their interpreter before moving to 0.2.0.
- The SDK repository’s `uv.lock` now selects Pillow 13.0.0 for optional integrations and no longer contains Pillow 12.3.0. Pillow is not a base SDK dependency. The uv constraint is not part of wheel metadata: if you install extras with pip, check your application’s own lockfile and upgrade Pillow to 13.0.0 or newer if it is present.
