# hOn Wine Cellar

Home Assistant integration for **Haier wine cellars** connected to the hOn app
(appliance type `WC`), tested with an HWS42GDAU1 dual-zone cellar.

It sends exactly the commands the hOn app sends, so changing one zone never touches the other.

> [!IMPORTANT]
> **Unofficial.** This project is not affiliated with, endorsed or supported by Haier, Haier Europe
> or hOn. It talks to the hOn cloud the way the hOn app does; that interface is not public, may
> change without notice, and using it may not be covered by the hOn terms of use. Use it at your
> own risk, with your own hOn account.
>
> To keep the load on the hOn cloud low it reads the cellar every 5 minutes, never more than
> once a minute whatever asks for it (the limit agreed with Haier for the original hOn
> integration in 2024), plus once shortly after each command.
> If Haier asks for this repository to be changed or removed, it will be.

## Why another hOn integration

The general hOn integrations change the light or a temperature with the `settings` command,
which carries every parameter. The cellar applies what it receives and resets the rest, so
toggling the light could set both zones to 5 °C
([Andre0512/hon#238](https://github.com/Andre0512/hon/issues/238)).

This integration only uses what the app uses, as read from the cloud's own command history:

| Action | Command |
|---|---|
| Light | `startProgram {lightStatus}` |
| Upper zone (1) program | `startProgram PROGRAMS.WC.<PROGRAM> {prCode, tempSel}`, family `[dashboard]` |
| Lower zone (2) program | `startProgram PROGRAMS.WC.<PROGRAM> {prCodeZ2, tempSelZ2}`, family `[dashboard]` |
| Recipe | `startProgram PROGRAMS.WC.IOT_<RECIPE> {tempSel or tempSelZ2}`, family `[download]` |

After every write, the parameters it must not touch are watched for five minutes; an unexpected
change raises a repair issue.

## Entities

Per cellar:

- **Upper/lower zone program** (select): red 13–20 °C, white 9–12 °C, sparkling 5–8 °C, plus the app's
  recipes (rosé 6, champagne 6, dessert 8, fortified 15, whisky 17 °C)
- **Upper/lower zone target temperature** (number, 5–20 °C): the program follows from the range
  that holds it. On models whose programs fix the temperature it is a read-only sensor instead
- **Upper/lower zone temperature** and **humidity**, **room temperature**, **error code** (sensors)
- **Light**
- **Connectivity** (binary sensor, diagnostic): whether the cellar is online in the hOn cloud

Programs, codes and ranges are read from the cloud's definitions for the model, not hard-coded.
On a cellar with one zone, or more than two, zones are numbered instead of upper/lower.

## Supported models

| Model | Status |
|---|---|
| HWS42GDAU1 | **Tested**: everything above, including recipes |
| HWS77GDAU1 | Expected to work: same behaviour reported in [Andre0512/hon#238](https://github.com/Andre0512/hon/issues/238), not yet confirmed |
| Model id 666 ("WC666") | Expected to work: same parameters reported in [hon-revived#78](https://github.com/mmalolepszy/hon-revived/pull/78), not yet confirmed |
| HWS34GGH1 (one zone) | Readings and light **confirmed** in [#1](https://github.com/crivabene/ha-hon-wine-cellar/issues/1). Two programs with a fixed temperature, red 16 °C and white 12 °C: choosing them from Home Assistant is not yet confirmed |

Other hOn wine cellars (appliance type `WC`) may work too: programs and zones are read from the
cloud for each model. If you try one, please report how it went with the
[New cellar model](https://github.com/crivabene/ha-hon-wine-cellar/issues/new?template=new_model.yml)
form, whether it works or not.

### Dashboard example

A card with both zones, their program and target, the light, an error warning and the last two
days. In a dashboard: **Edit → Add card → Manual**, then paste:

```yaml
type: vertical-stack
cards:
  - type: heading
    heading: Wine cellar
    icon: mdi:bottle-wine
  - type: grid
    columns: 2
    square: false
    cards:
      - type: tile
        entity: sensor.wine_cellar_upper_zone_temperature
        name: Upper zone
        color: red
      - type: tile
        entity: sensor.wine_cellar_lower_zone_temperature
        name: Lower zone
        color: amber
      - type: tile
        entity: select.wine_cellar_upper_zone_program
        name: Program
        features:
          - type: select-options
      - type: tile
        entity: select.wine_cellar_lower_zone_program
        name: Program
        features:
          - type: select-options
      - type: tile
        entity: number.wine_cellar_upper_zone_target_temperature
        name: Target
        features:
          - type: numeric-input
            style: buttons
      - type: tile
        entity: number.wine_cellar_lower_zone_target_temperature
        name: Target
        features:
          - type: numeric-input
            style: buttons
      - type: tile
        entity: sensor.wine_cellar_upper_zone_humidity
        name: Humidity
        color: blue
      - type: tile
        entity: sensor.wine_cellar_lower_zone_humidity
        name: Humidity
        color: blue
  - type: tile
    entity: light.wine_cellar_light
    name: Light
    features:
      - type: toggle
  - type: conditional
    conditions:
      - condition: state
        entity: sensor.wine_cellar_error_code
        state_not: "00"
    card:
      type: markdown
      content: >-
        ⚠️ **The wine cellar reports an error** (code
        `{{ states('sensor.wine_cellar_error_code') }}`).
  - type: history-graph
    title: Last 48 hours
    hours_to_show: 48
    entities:
      - entity: sensor.wine_cellar_upper_zone_temperature
        name: Upper zone
      - entity: sensor.wine_cellar_lower_zone_temperature
        name: Lower zone
      - entity: sensor.wine_cellar_room_temperature
        name: Room
```

Entity IDs follow the device name and the language Home Assistant had when the integration was
set up. The example uses the English ones; if yours differ, find them under
**Settings → Devices & services → hOn Wine Cellar → device**, or pick them in the card editor.

| English | Italian |
|---|---|
| `sensor.wine_cellar_upper_zone_temperature` | `sensor.cantinetta_temperatura_zona_superiore` |
| `sensor.wine_cellar_upper_zone_humidity` | `sensor.cantinetta_umidita_zona_superiore` |
| `select.wine_cellar_upper_zone_program` | `select.cantinetta_programma_zona_superiore` |
| `number.wine_cellar_upper_zone_target_temperature` | `number.cantinetta_temperatura_impostata_zona_superiore` |
| `sensor.wine_cellar_room_temperature` | `sensor.cantinetta_temperatura_ambiente` |
| `sensor.wine_cellar_error_code` | `sensor.cantinetta_codice_errore` |
| `light.wine_cellar_light` | `light.cantinetta_luce` |
| `binary_sensor.wine_cellar_connectivity` | `binary_sensor.cantinetta_connettivita` |

The lower zone uses `lower_zone` / `zona_inferiore` in place of `upper_zone` / `zona_superiore`.
On a single-zone cellar the zone is called `zone_1` / `zona_1`. Installations from before v0.5.0
keep their original `zone_1` / `zone_2` IDs.

### Things worth knowing

- The cellar works in **whole °F** internally: a 16 °C target is stored as 61 °F and reported back
  as 16.1 °C. Targets are therefore shown rounded to whole degrees; measured temperatures have a
  real resolution of 1 °F (about 0.56 °C).
- Recipes exist only in the app: they set a temperature and the cellar runs the base program whose
  range holds it (rosé → sparkling at 6 °C). The integration remembers the last recipe per zone from
  the cloud's command history, for as long as the target stays at the recipe's temperature.
- The cloud is read every 5 minutes, plus 15 s after each command to confirm it. Commands from
  Home Assistant show up at once; changes made in the app or on the cellar take up to the next
  read. See [Updating more or less often](#updating-more-or-less-often).

- When the cellar drops off its Wi-Fi, **Connectivity** turns off and the sensors keep the last
  values the cloud has, so you can see when it went quiet; light, program and target (where it
  can be set) become unavailable until it is back, because a command could not reach it. If the hOn cloud itself
  cannot be reached, every entity is unavailable. An automation on Connectivity being off for an
  hour or so is a good way to hear about it.

### Updating more or less often

A cellar changes slowly, so the default is one read every 5 minutes. You can change that with the
standard Home Assistant method; whatever you set, the integration never reads the cloud more than
once a minute.

**More often** (e.g. to notice an error or a change made in the app sooner): add an automation
that refreshes the cellar. Updating any one of its entities updates them all.

```yaml
alias: Wine cellar - refresh every minute
triggers:
  - trigger: time_pattern
    minutes: "/1"
actions:
  - action: homeassistant.update_entity
    target:
      entity_id: sensor.wine_cellar_upper_zone_temperature
```

**Less often, or on your own schedule**: Settings → Devices & services → hOn Wine Cellar → ⋮ →
**System options** → turn off **Enable polling for changes**, then refresh from an automation
like the one above, e.g. every 15 minutes (`minutes: "/15"`), only during the day, or when you
open the dashboard. Commands are still confirmed by their own re-read.

## Installation

Requires Home Assistant 2026.10 or later and an hOn app account with the cellar already set up
in the app.

### Marketplace (recommended)

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=crivabene&repository=ha-hon-wine-cellar&category=integration)

Or open **Settings → Marketplace**, search for **hOn Wine Cellar**, download it and restart
Home Assistant. On Home Assistant 2026.10, use HACS instead: the steps are the same.
You will be offered updates when a new release comes out.

### Manual

1. Download `hon_wine.zip` from the
   [latest release](https://github.com/crivabene/ha-hon-wine-cellar/releases/latest).
2. Extract it into `config/custom_components/hon_wine/` (create the folders if needed), so that
   `config/custom_components/hon_wine/manifest.json` exists.
3. Restart Home Assistant.

From the Terminal & SSH add-on, the same in one go:

```sh
mkdir -p /config/custom_components/hon_wine && cd /config/custom_components/hon_wine && \
  wget -q https://github.com/crivabene/ha-hon-wine-cellar/releases/latest/download/hon_wine.zip && \
  unzip -o hon_wine.zip && rm hon_wine.zip
```

To update, repeat the steps with the new release.

### Set up

[![Open your Home Assistant instance and start setting up hOn Wine Cellar.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=hon_wine)

Or: Settings → Devices & services → **Add integration** → **hOn Wine Cellar**, then sign in with
the email and password of your hOn app account.

Do not run it alongside another hOn integration for the same cellar: their `settings` commands
would still reset the zones.

## Languages

English, Italian, German, French, Spanish, Portuguese, Dutch and Polish. Home Assistant picks the
one matching its language setting.

Corrections from native speakers and new languages are welcome: see
[CONTRIBUTING.md](CONTRIBUTING.md#translations).

## Troubleshooting

Settings → Devices & services → hOn Wine Cellar → ⋮ → **Download diagnostics** gives the model's
command definitions, the current state and the last commands the cellar received. Account ids,
MAC address, serial number, location and credentials are removed. Attach it to an issue to help
support another model.

Debug logging:

```yaml
logger:
  logs:
    custom_components.hon_wine: debug
```

## Development

```sh
python3 -m venv .venv && .venv/bin/pip install -r requirements_test.txt
.venv/bin/python -m pytest
.venv/bin/ruff check . && .venv/bin/ruff format --check .
```

CI also runs Home Assistant's `hassfest` and the HACS validation.

The cloud is replaced by responses captured from a real cellar (anonymised) in
`tests/hon_wine/fixtures.py`.

## Contributing

Support for other hOn wine cellars is very welcome, and usually needs only a few diagnostics files
recorded while using the hOn app: see [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits

The hOn endpoints and the CIAM/PKCE login are those of the hOn mobile app, as documented by
[pyhOn](https://github.com/Andre0512/pyhOn) and
[DerTakku/hOn-Wine-HACS](https://github.com/DerTakku/hOn-Wine-HACS), which this integration
started from.

Haier and hOn are trademarks of their respective owners, used here only to describe the
appliances this integration works with.

## License

MIT, see [LICENSE](LICENSE) and [NOTICE](NOTICE).
