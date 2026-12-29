# ESPHome Projects - Agent Guidelines

## Set up and run

In a fresh Python virtual environment, run `python -m pip install -r requirements.txt`. In a clean checkout, copy `secrets.example.yaml` to `smart-scale/secrets.yaml` only if absent. Run `esphome config smart-scale/smart-scale.yaml` and check for a valid configuration. It exits without flashing. Never overwrite device secrets. See [scale hardware and calibration](smart-scale/README.md) before changing the package.

## Packages

Keep logic and assets in `<package>/` beside `<package>.yaml`. Expose tunables in top-level `substitutions:`. Document hardware, wiring, overrides and calibration in the package README.

For adapted firmware, document the baseline and local patches there. On a watcher issue, diff upstream against `reviewedRef` in [upstreams.json](upstreams.json), port applicable changes, preserve local patches and update the reviewed ref.

Follow [CI](.github/workflows/validate.yml) for every device YAML. Supply placeholders only where no secrets file or symlink exists. Run `esphome config <package>/<package>.yaml` and also `esphome compile <package>/<package>.yaml` for lambdas, component, board or framework changes. Never commit secrets or `.esphome/`.

## Deployment

Merge via PR after CI. In infra, keep `roles/esphome_devices/files/devices/` wrappers limited to identity, substitutions, secret references, board/pin overrides and deployment settings. Import our packages at `@main` without Renovate annotations. Pin direct third-party imports to tags/refs with `# renovate:` in infra.

Merging leaves firmware unchanged. Syncing to lev-haos and manually flashing or OTA updating are separate deployment steps requiring authorization.
