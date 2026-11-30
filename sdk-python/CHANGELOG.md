# Python SDK changelog

## Planned 0.2.0 (unreleased)

- The `pydantic-ai` and `all` extras now require Pydantic AI `>=1.107.7,<2`; projects pinned to 0.x must migrate before updating. The repository lock resolves Hugging Face Hub to 1.x for compatibility. The `httpx2>=2.12.0` and `httpcore2>=2.10.0` floors protect the uv lock only; pip consumers should verify their own resolved versions.

The release PR must bump the package version and date these notes. Until then, the version stays at the already-published 0.1.3 so an unrelated monorepo tag cannot publish 0.2.0.

- Python 3.11 or newer is required. Projects on Python 3.10 must upgrade their interpreter before moving to 0.2.0.
- The SDK repository’s `uv.lock` now selects Pillow 13.0.0 for optional integrations and no longer contains Pillow 12.3.0. Pillow is not a base SDK dependency. The uv constraint is not part of wheel metadata: if you install extras with pip, check your application’s own lockfile and upgrade Pillow to 13.0.0 or newer if it is present.
