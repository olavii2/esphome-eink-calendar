# E-paper calendar for Home Assistant (ESPHome)

A 7.5" e-paper wall calendar that shows your Home Assistant calendars and the
current weather. It runs on the ESP32 driver board that comes with the
Waveshare display: no Raspberry Pi, no cloud service.

🇫🇮 [Suomeksi](README.fi.md)

![E-paper calendar in its 3D printed case on a desk stand](docs/cover.jpg)

**Features**

- The next 7 days of events from one or more Home Assistant calendars, grouped by day
- Large date and weather panel: temperature, conditions, wind, humidity, pressure
- Uses red on 3-colour (black/white/red) panels for today and weekends
- Weather from a `weather.*` entity (e.g. Met.no) **or** from your own weather station sensors
- Updates every 15 minutes, and redraws only when new data has arrived
- Every text can be translated (English by default, Finnish example included)

## Hardware

| Part | Notes |
|---|---|
| Waveshare 7.5" e-Paper, 800×480 | Black/white V2 or black/white/red (B) version |
| Waveshare e-Paper ESP32 Driver Board | Tested with Rev 3. Often bundled with the display |
| USB cable + 5 V USB power supply | The cable must carry data for the first flash |
| 3D printed case (optional) | [Waveshare 7.5" E-Ink case on MakerWorld](https://makerworld.com/en/models/3856271-waveshare-7-5-e-ink-case-esp32-e-paper-frame) |

**Check which panel you have.** The sticker on the back of the panel tells
you. For example, **075RW-Z08** is the 3-colour black/white/red panel. The
product box does not always match the panel inside.

Connect the panel's flat cable (FPC) directly to the driver board: contacts
facing the board, pushed fully in, and the latch closed. If the image stays
blank or looks washed out, try the other position of the board's A/B switch.

## Case

A matching 3D printed case is on MakerWorld:
**[Waveshare 7.5" E-Ink Display Case – ESP32 E-Paper Frame](https://makerworld.com/en/models/3856271-waveshare-7-5-e-ink-case-esp32-e-paper-frame)**

- Size 187 × 128 × 25.9 mm. Wall mount (keyholes 100 mm apart) or desk stand (12° tilt)
- No glue: the panel is held by the frame and the board clips in
- USB-C access from the side, pinholes for EN and BOOT
- Prints without supports. Needs a bed wider than 187 mm
- Hardware: 4× M3×12 countersunk screws

## Installation

You need Home Assistant with the **ESPHome Builder** add-on (or the ESPHome
command-line tool on any computer).

### 1. Home Assistant: the data sensor

Home Assistant collects the events and weather into one sensor,
`sensor.eink_calendar`, every 15 minutes. Pick **one** of the two files:

| File | Use when |
|---|---|
| [`homeassistant/eink_calendar.yaml`](homeassistant/eink_calendar.yaml) | Weather comes from a `weather.*` entity (e.g. Met.no `weather.forecast_home`) |
| [`homeassistant/eink_calendar_station.yaml`](homeassistant/eink_calendar_station.yaml) | You have your own weather station with separate sensors (Ecowitt, Netatmo, …) |

In the file:

1. Replace `calendar.family` with your own calendar entities. You can list as many as you like.
2. Replace the weather entity IDs with your own.
3. Optional: translate the texts marked `{# text #}`.

Add it to Home Assistant in one of two ways:

- **As a package (recommended).** In `configuration.yaml`, add:
  ```yaml
  homeassistant:
    packages: !include_dir_named packages
  ```
  Then save the file as `/config/packages/eink_calendar.yaml`.
- **Or** copy the list item under `template:` into your existing `template:` section.

Then go to **Developer tools → YAML → Check configuration** and restart Home
Assistant. Open **Developer tools → States** and find `sensor.eink_calendar`.
Its attributes should look like this:

```
events: T|Today|10:00|Dentist
        N|Tomorrow|all day|Holiday
temp:   -3°
line1:  Partly cloudy
line3:  Wind 15.1 (25.0) km/h SW
line4:  78 %, 1012 hPa
```

### 2. ESPHome: the display

1. In ESPHome Builder, create a new device and choose ESP32.
2. Open **Edit** and replace the contents with
   [`esphome/eink-calendar.yaml`](esphome/eink-calendar.yaml). **Keep your own `api: encryption: key:`**, or add `eink_api_key` to your ESPHome `secrets.yaml`.
3. Set the panel in `substitutions`:

   | Panel | `display_model` |
   |---|---|
   | Black/white/red (e.g. sticker 075RW-Z08) | `7.50in-bv3-bwr` |
   | Black/white V2 | `7.50inV2` |

4. **Install.** Do the first install over USB:
   - Choose **Plug into this computer** (Chrome or Edge, with Home Assistant opened over HTTPS).
   - Or choose **Manual download → Factory format** and flash the file at [web.esphome.io](https://web.esphome.io).

   After the first install, updates go over Wi-Fi (**Wirelessly**).
5. Home Assistant discovers the device: **Settings → Devices & services → Discovered → ESPHome**.

The display draws itself a few seconds after the device connects to Home
Assistant. A 3-colour refresh takes 20–30 seconds and flickers a lot. That is
normal.

## Customising

- **Language**: change the `day_*`, `month_*` and `txt_*` substitutions in the ESPHome file, and the `{# text #}` texts in the Home Assistant file. See [Finnish example](README.fi.md#kieli).
- **Left panel lines**: `line1`–`line4` are free text. Put anything you like there in the Home Assistant template, such as indoor temperature or the next bin collection.
- **Refresh interval**: change `minutes: /15` in the Home Assistant file. Don't refresh 3-colour panels much more often than every few minutes.
- **Calendar range**: change `days: 7`. The screen fits about 12 events.
- **Other ESP32 boards**: change the `pin_*` substitutions to match your wiring.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Log: `Timeout while displaying image!` | Flip `busy_inverted` (`"true"` ↔ `"false"`) |
| Grainy, noisy image | Wrong `display_model`. Check the sticker on the panel |
| Red parts are black | Use `7.50in-bv3-bwr`. Red needs a 3-colour panel |
| Log: `CRASH DETECTED … Task wdt` | Keep the `CONFIG_ESP_TASK_WDT_TIMEOUT_S` setting. ESPHome rolls back to the previous firmware automatically |
| Nothing at all on the panel | Check the FPC cable and try the A/B switch |
| Weather is missing, shows `-` | Check the weather entity IDs. After a Home Assistant restart it appears once the weather source has sent its first values |
| Display not updating | Check that `sensor.eink_calendar` has attributes in Developer tools. Check the ESPHome logs for `Got attribute state` |
| Log: `… took a long time for an operation` | Harmless. E-paper refreshes are slow |

## How it works

```
Home Assistant                                ESP32 + e-paper
────────────────────────────                  ─────────────────────────────
template sensor (every 15 min)                ESPHome subscribes to the
  calendar.get_events (7 days)   ── API ──▶   sensor's attributes; 3 s after
  weather → temp, line1–line4                 the last change it redraws
  → sensor.eink_calendar                      the screen once
```

All date logic and formatting happens in Home Assistant, so the ESPHome side
only draws text.

## License

© 2026 olavii2. Licensed under [CC BY-NC 4.0](LICENSE): you may share and
modify this project for non-commercial use with credit. **Selling it, or
products built from it, is not allowed.**
