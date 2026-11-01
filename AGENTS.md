# Agent guidance

`nbx` is a Bash CLI for NetBox REST and GraphQL APIs. Keep changes focused on the script, its Nix packaging, and examples.

## Development

- Requirements: Bash, awk, `curl`, and `jq`.
- Check shell syntax with `bash -n nbx.sh`; review examples under `examples/` when changing command behavior.
- Do not use real NetBox credentials or perform live API mutations while validating changes.
- Load the `shell` skill before changing shell code and the `nix` skill before changing Nix files.

## CI

- Before changing CI, inspect the current guidance in `pschmitt/ci-workflows`. Pin shared reusable workflow and action references to `@main`.
