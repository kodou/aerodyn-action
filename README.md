# kodou/aerodyn-action

This is the public repository `kodou/aerodyn-action`. It holds the Aerodyn GitHub
Action, so that workflows in other organisations can use it. The source is the
private repository `kodou/aerodyn`, directory `aerodyn-action/`; this repository's
root is a copy of that directory plus a generated `requirements.txt`.

`action.yml` installs aerodyn from `requirements.txt` with `pip install
--require-hashes --no-deps --only-binary :all:`. The file pins aerodyn and its whole
runtime closure by exact version and sha256 hash. The `version` input must equal the
pinned aerodyn version, or the Action fails before installing anything.

The Action needs a Linux x86_64 runner for now.

How to use the Action: see [docs/github-action.md](https://github.com/kodou/aerodyn/blob/main/docs/github-action.md)
in `kodou/aerodyn`.

## Release checklist

1. In `kodou/aerodyn`, set the release version in `pyproject.toml` and build the wheels (`make wheel`, one per platform) into one directory.
2. Run `scripts/release_action.sh --wheel-dir DIR vX.Y.Z TARGET` on the commit tagged `action-vX.Y.Z`. It copies `aerodyn-action/` into TARGET (a clone of `kodou/aerodyn-action`) and writes `requirements.txt` there with `tools/action_requirements.py` (uv must be on PATH; it refuses a version that differs from `pyproject.toml`).
3. Upload to PyPI the same wheel files that were hashed, unchanged.
4. The script also test-installs `requirements.txt` in a fresh venv with the Action's flags, runs `aerodyn-ci --help`, and only then commits and tags in TARGET.
5. Note the commit SHA the script prints (the last line of its output).
6. Update the commit SHA and the version together in `docs/github-action.md` of `kodou/aerodyn`.
