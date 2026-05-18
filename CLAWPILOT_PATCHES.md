# Clawpilot Patches

This branch (`clawpilot-patches`) carries downstream patches used by the
[Clawpilot Dreaming](https://github.com/anthonyshaw_microsoft/m) feature.

Currently based on upstream `python-v0.24.1`.

## Patches

### Drop `abi3-py39` pyo3 feature

Upstream pyo3 bindings target the limited Python 3.9 ABI for forward
compatibility. Clawpilot embeds a specific CPython 3.12 (via CSnakes) and
wants the native cp312 ABI - better pyo3 perf and access to APIs not in the
limited surface.

## Maintenance

Rebase onto upstream tags periodically. The branch will be force-pushed
whenever we re-rebase, so consumers should pin a specific commit SHA in
their requirements rather than the branch tip.
