# Home Assistant & ESPHome Configs

My smart-home setup: wall-tablet and phone dashboards for [Home Assistant](https://www.home-assistant.io/), plus [ESPHome](https://esphome.io/) firmware for DIY and re-flashed devices around the house.

> Names, network addresses, Wi-Fi credentials and location are removed or replaced. The people in these dashboards are shown as **Alex** and **Sam**.

## What's here

```
dashboards/
  wall-tablet.json     Wall-mounted tablet dashboard (Home, Climate, Living Room, Kitchen, bedrooms)
  home.json            Phone dashboard: per-person views, vehicle status, quick controls
www/
  tablet-weather.html  Lightweight clock + weather tile (Open-Meteo, no API key) shown in an iframe card
esphome/
  office-desk-lights.yaml   4-channel PWM desk LEDs with hold-to-dim buttons and animations exposed as an HA service
  office-fan-remote.yaml    ESP8266 that replaces a ceiling-fan remote (off / low / med / high / light)
  bedroom-lamp.yaml         Re-flashed RGBWW smart bulb (MY9231 driver) running ESPHome instead of the cloud firmware
  living-desk-light.yaml    Simple relay light
  bathroom-vent.yaml        Vent-fan relays plus temperature/humidity with a moving average for auto-run
  custom_components/KridaI2CDimOut.h   Custom FloatOutput for a Krida 4-channel I2C AC dimmer
  secrets.yaml.example
```

## Dashboard highlights

- **Wall tablet:** a big clock and weather row, room-by-room controls, cameras on demand, and appliance status tiles for the washer, dryer and dishwasher with time remaining.
- **Per-person "awake / sleeping" modes:** tapping a button flips an `input_boolean`, which changes the lighting and suppresses noisy automations while someone naps.
- **Shower routine:** a multi-step `input_select` with live status, icon and color templates (Off → Warming → Showering → Squeegeeing).
- **Vehicle card:** charge level, range, charging state, sentry mode, locks, frunk and trunk from the Tesla integration.
- **Glow effects:** icons glow when their light is on, using `card-mod` and Jinja templates.

The dashboards are raw Lovelace JSON from the `lovelace/config` WebSocket API. You can paste them in through **Raw configuration editor** after renaming the entities to match yours.

### Custom cards used (via HACS)

[Mushroom](https://github.com/piitaya/lovelace-mushroom) · [stack-in-card](https://github.com/custom-cards/stack-in-card) · [vertical-stack-in-card](https://github.com/ofekashery/vertical-stack-in-card) · [card-mod](https://github.com/thomasloven/lovelace-card-mod) · [Universal Remote Card](https://github.com/Nerwyn/android-tv-card) · [Vacuum Card](https://github.com/denysdovhan/vacuum-card) · [WebRTC Camera](https://github.com/AlexxIT/WebRTC)

## Using the ESPHome configs

1. Copy `esphome/secrets.yaml.example` to `esphome/secrets.yaml` and fill it in.
2. `esphome run esphome/office-desk-lights.yaml` (or add the files in the ESPHome Device Builder add-on).
3. The devices show up in Home Assistant through the native API.

To use the weather tile, copy `www/tablet-weather.html` to your HA `config/www/` folder. Then add an iframe card pointing at `/local/tablet-weather.html?lat=YOUR_LAT&lon=YOUR_LON`.

## License

MIT
