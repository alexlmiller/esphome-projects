# ESPHome Projects

## Set up and run

In a fresh checkout with an active Python 3.14 virtual environment, use the example file only. Stop if a secrets file or symlink exists.

```sh
(
  set -e
  cd wyze-outdoor-plug
  test ! -e secrets.yaml && test ! -L secrets.yaml || exit 1
  python -m pip install -r ../requirements.txt
  cp -n ../secrets.example.yaml secrets.yaml
  esphome config wyze-outdoor-plug.yaml
)
```

Expect `Configuration is valid!` and exit 0. Review the GPIO15 and GPIO5 strapping warnings. Check the [relay restore options and boot logic](wyze-outdoor-plug/wyze-outdoor-plug.yaml). Stop without connecting or flashing hardware.

## Packages

See [product requirements](docs/PRD.md) and [design](docs/DESIGN.md).

Keep calculations metric and use `!secret` for credentials. Keep logic and assets in `<package>/` beside `<package>.yaml`. Expose tunables in top-level `substitutions:`. Document hardware, wiring, overrides and calibration in the package README.

Renovate tracks Actions, the ESPHome pin and tagged external components. Pin adapted and branch-only sources to reviewed refs. For adapted firmware, document the baseline and local patches there. On a watcher issue, diff upstream against `reviewedRef` in [upstreams.json](upstreams.json), port applicable changes, preserve local patches and update the reviewed ref.

Follow [CI](.github/workflows/validate.yml) for every device YAML. Supply placeholders only where no secrets file or symlink exists. Run `esphome config <package>/<package>.yaml` and also `esphome compile <package>/<package>.yaml` for lambdas, component, board or framework changes. Never commit secrets or `.esphome/`.

## Deployment

Merge via PR after CI. In infra, keep `roles/esphome_devices/files/devices/` wrappers limited to identity, substitutions, secret references, board/pin overrides and deployment settings. Import our packages at `@main` without Renovate annotations. Pin direct third-party imports to tags/refs with `# renovate:` in infra.

Merging leaves firmware unchanged. Syncing to lev-haos and manually flashing or OTA updating are separate deployment steps requiring authorization.
