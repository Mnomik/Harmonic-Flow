# Build and reproducibility

## Source inventory

- Published tag: [v1.2.0-beta](https://github.com/Mnomik/Harmonic-Flow/tree/v1.2.0-beta).
- Application entry point: `Harmonic_Flow_v1_2_FinalCandidate.py`. The current source file matches the release tag's Git blob SHA.
- Dependencies: Python 3, its standard-library `math` and Tkinter modules, and CustomTkinter (`requirements.txt`). The requirements file does not pin an exact CustomTkinter version.
- Refer to [README.md](README.md#run-from-source) for the source launch instructions.

## Checks performed (2026-12-20)

- Python 3.12.16: source syntax compilation passed without launching the GUI.
- HarmonicEngine: all 24 Camelot input keys return only valid Camelot key identifiers; this is a basic smoke test, not a validation of musical transition rules or UI behavior.
- The Windows release lists the original installer and its SHA-256 digest (see [RELEASES.md](RELEASES.md)). The installer was not independently downloaded, hashed or executed for this review.

## Reproducing the Windows installer

Not yet verified. The published source tree does not include an installer configuration, packaging script or locked dependency environment. To reproduce the installer, the original Windows packaging configuration, exact Python/CustomTkinter versions, resolution of transitive dependencies, packaging tool versions and any build-only assets must be recovered and tested on Windows. Do not treat a successful source launch as proof of binary reproducibility.

No dependency versions, application source or existing release assets were changed during this documentation review.
