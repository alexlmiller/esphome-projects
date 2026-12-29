# ESPHome Projects

ESPHome packages and build notes for Home Assistant. Pick a device for wiring, configuration and calibration.

<img src="desk-controller/images/dashboard.jpeg" width="300" alt="Home Assistant showing desk height, four presets and time spent standing">

## Devices

- [Standing desk](desk-controller/) with RJ12 controls and sit/stand tracking
- [Wyze Outdoor Plug](wyze-outdoor-plug/) with two outlets and power monitoring
- [Emporia Vue](emporia-vue/) whole-home energy monitor
- [Mitsubishi mini-splits](mitsubishi-cn105/) over CN105
- [Eco-Flo ERV](eco-flow-erv/) with bench-tested UART controls, installation checks pending
- [Smart scale](smart-scale/) with two user profiles, still in development
- [Sauna controller](https://github.com/alexlmiller/sauna-controller) in a separate repo

## Try it with an agent

```text
Read AGENTS.md in https://github.com/alexlmiller/esphome-projects first.
Validate the Wyze Outdoor Plug with example settings in a clean checkout.
Show me how each outlet behaves after a reboot. Don't flash or operate hardware.
```

## Using these configs

[Check the plug without hardware](AGENTS.md#set-up-and-run). To use a package, start with the [Wyze import example](wyze-outdoor-plug/README.md#usage). Override substitutions in your own device YAML. Pin a reviewed commit instead of `@main` to control updates. Keep credentials in local `secrets.yaml` and point remote logging at your own collector.

## Contributing

Report compatibility issues and broken links. Discuss bigger features before opening a PR. See [package checks](AGENTS.md#packages) and the [MIT license](LICENSE).
