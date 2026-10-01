# Apollo Automation ESPHome component overrides

ESPHome components Apollo products need ahead of an [ESPHome](https://github.com/esphome/esphome) release: temporary carries of upstream components with pending fixes, removed once the fix ships, plus small components that aren't in ESPHome yet.

## Usage

```yaml
external_components:
  - source: github://ApolloAutomation/esphome-components@main
    components: [ sen5x, sensirion_common ]
    refresh: 1d
```

## Current components

### sen5x (+ sensirion_common dependency)

Adds an optional `model:` key (`sen50` / `sen54` / `sen55`) that overrides the sensor's product name autodetection:

```yaml
sensor:
  - platform: sen5x
    model: sen55
    # ...
```

Some Sensirion SEN55 field units report `SEN54` on the product name register even though the NOx sensing element is present and functional, which makes stock ESPHome disable the NOx sensor (`NOx requires a SEN55`). Setting `model: sen55` keeps NOx enabled on those units. When the configured model does not match what the device reports, a warning is logged; readings for capabilities the physical device lacks may be invalid.

Based on ESPHome `dev` (commit `e931919fb`) plus the override change (`4ee1e864d`), pending upstream submission. `sensirion_common` is carried unmodified because `sen5x` depends on its string helper.

### w5500_link_monitor

Polls a W5500's link status over SPI while the device runs on WiFi, so firmware that brings up one network interface per boot can reboot into Ethernet when a cable is plugged in. Shares the SPI bus and pins of the `ethernet:` block it points at, and only one of the two ever owns the bus on a given boot.

```yaml
ethernet:
  id: eth
  type: W5500
  enable_on_boot: false
  # ...

w5500_link_monitor:
  id: link_monitor
  ethernet_id: eth
  on_link_up:
    # save the interface choice, then reboot

esphome:
  on_boot:
    - priority: 205
      then:
        - w5500_link_monitor.start:
            id: link_monitor
            wait_for_link_cycle: !lambda "return id(eth_boot_failed);"
```

Copied from [NabuCasa/aux-2](https://github.com/NabuCasa/aux-2) with the author's go-ahead. Apollo additions:

- Checks the W5500 version register before polling and stays idle when no chip answers, for boards where the Ethernet module is optional.
- `wait_for_link_cycle` makes the monitor see the link drop before it fires again. Set it after an Ethernet boot that got no IP, so a cable with link but no DHCP doesn't reboot the device back and forth.

## License

Same terms as upstream ESPHome; see [LICENSE](LICENSE). Component code copyright the ESPHome authors and contributors.
