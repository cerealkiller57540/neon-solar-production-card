<div align="center">

# ☀️ Neon Solar Production Card

**A solar panel in perspective for Home Assistant: the cells light up with your production, and the glass reacts to rain and frost.**

[![HACS Custom][hacs-badge]][hacs-url]
[![Release][release-badge]][release-url]
[![Validate][validate-badge]][validate-url]
[![License: MIT][license-badge]][license-url]

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=cerealkiller57540&repository=neon-solar-production-card&category=plugin)

<img src="https://raw.githubusercontent.com/cerealkiller57540/neon-solar-production-card/main/images/main.png" alt="Neon Solar Production Card on a sunny day" width="480">

</div>

The number of lit cells follows the current power, and their colour goes from cold to hot as production rises. A WebGL layer on the glass draws the rain and the frost. It can also draw a sun reflection placed from the elevation and azimuth of `sun.sun`; it is off by default, because it passes over the number around noon.

<p>
  <img src="https://raw.githubusercontent.com/cerealkiller57540/neon-solar-production-card/main/images/rain.png" alt="Rain drops on the panel" width="400">
  <img src="https://raw.githubusercontent.com/cerealkiller57540/neon-solar-production-card/main/images/frost.png" alt="Frost growing on the panel" width="400">
</p>

## ✨ Features

- **Panel in perspective** whose cells light up with the production, in watts or kilowatts.
- **Optional sun reflection** on the glass, driven by `sun.sun` (off by default).
- **Rain and frost** driven by a `weather` entity: drops slide down and bend the reflection, frost branches grow from the edges when it gets cold.
- **The figure is projected on the glass**, in the same perspective as the cells.
- **Optional readouts**: energy of the day, forecast, and any extra sensor.
- **Sparkline** of the recent history, with an optional production threshold line.
- **Night mode** from the sun's elevation, or earlier from a light sensor.
- **Full visual editor**, with no YAML needed.
- **Tap, hold and double-tap actions.**
- **Easy on phones and tablets**: animations are reduced by default there, and the shader stops when the card is off-screen.

## 📦 Installation

### HACS (recommended)

1. Click the **Open in HACS** button above, or add this repository as a custom repository in HACS (category **Dashboard**): `https://github.com/cerealkiller57540/neon-solar-production-card`.
2. Download **Neon Solar Production Card**.
3. Reload your browser.

HACS registers one resource, `neon-solar-production-card.js`. The card type is `custom:neon-solar-card-webgl`.

### Manual

1. Copy [`dist/neon-solar-production-card.js`](dist/neon-solar-production-card.js) to `config/www/neon-solar-production-card/`.
2. Add a dashboard resource: URL `/local/neon-solar-production-card/neon-solar-production-card.js`, type **JavaScript module**.

## 🚀 Usage

Add a card from the dashboard editor and search for **Solar**, or use YAML:

```yaml
type: custom:neon-solar-card-webgl
entity: sensor.solar_power
name: Solar production
max_power: 5000                          # peak power of your panels, in W
daily_entity: sensor.solar_energy_today  # optional
forecast_entity: sensor.solar_forecast   # optional
weather_entity: weather.home             # optional — icon, rain and frost
```

## ⚙️ Options

| Option | Type | Default | Description |
|---|---|---|---|
| `entity` | string | **required** | Current production sensor |
| `input_unit` | string | `W` | Unit of that sensor: `W` or `kW` |
| `max_power` | number | `5000` | Peak power of the installation, in W. It sets how many cells light up |
| `name` | string | — | Card title |
| `daily_entity` | string | — | Energy produced today |
| `forecast_entity` / `forecast_unit` | string | — / `W` | Forecast sensor and its unit (`W` or `kW`) |
| `secondary_entity`, `secondary_label`, `secondary_unit` | string | — | Any extra sensor, with its label and unit |
| `weather_entity` | string | — | Header icon, rain and frost |
| `luminosity_entity` / `night_threshold` | string / number | — / `10` | Light sensor; at or below the threshold (lux) the card switches to night |
| `production_threshold` | number | — | Draws a line on the sparkline; below it (in W), the figure is replaced by "Waiting for sun" |
| `decimal_places` | number | `0` | Decimals of the minimum, average and maximum under the sparkline |
| `show_history` / `show_efficiency` | bool | `true` | Sparkline / percentage of peak power |
| `reduce_animations` | bool | `true` on mobile, else `false` | Fewer animations |
| `font_size` | string | `medium` | `small`, `medium` or `large` |
| `color_primary`, `color_cold`, `color_mid`, `color_hot`, `color_text`, `color_title` | colour | theme | Any CSS colour, including `var(--my-variable)` |
| `tap_action`, `hold_action`, `double_tap_action` | object | `more-info`, `more-info`, `none` | `more-info`, `navigate`, `url`, `perform-action`, `toggle`, `none` |

### Glass, rain and frost

| Option | Default | Description |
|---|---|---|
| `sheen_inten` | `0` | Strength of the sun reflection. `0` = off, `0.77` = bright |
| `sheen_gl` | `true` | WebGL layer. When off, the glass keeps a plain CSS sweep |
| `value_perspective` | `true` | Project the figure on the glass |
| `rain_lvl` | `0` | `0` = follows the weather, otherwise forces the amount of rain (up to `1`) |
| `frost_auto` | `true` | Frost follows the temperature of `weather_entity` |
| `frost_below` | `3` | Frost appears at or below this temperature, in °C |
| `frost_lvl` | `0` | `0` = follows the weather, otherwise forces the amount of frost (up to `1`) |
| `frost_style` | `dendrites` | `dendrites` (branches) or `cells` (crystals) |

The other `sheen_*`, `value_*`, `rain_*` and `frost_*` settings, along with the title and glow effects, are easiest to tune from the visual editor. Its **Always visible (demo)** toggles show rain or frost whatever the weather, so you can adjust them without waiting for winter.

## ❓ FAQ

**Which languages are supported?** English and French. The editor follows your Home Assistant language: French if it is French, English otherwise. On the card itself, the default title and the 24-hour heading are translated; the short labels (`TODAY`, `FORECAST`, `Efficiency`, `MIN`, `AVG`, `MAX`) and "Waiting for sun" stay in English.

**Only a few cells light up at full sun.** Set `max_power` to the real peak power of your panels, in watts. If your sensor reports kilowatts, also set `input_unit: kW`.

**There is no rain or frost.** Both need `weather_entity`. Rain follows the condition (`rainy`, `pouring`, `lightning-rainy`, `snowy-rainy`), frost follows the entity's `temperature` attribute.

**Some cards go blank on my Android phone.** Android WebViews keep at most 8 WebGL contexts per page and drop the oldest one. This card uses one; set `sheen_gl: false` if you run many WebGL cards on the same view.

**Which theme is in the screenshots?** Neo Tokyo, the author's own dark theme (not published). The card works with any theme.

## 🌃 More neon cards

This card is part of a family. See the full collection at [**Home-Assistant-Neon-Cards**](https://github.com/cerealkiller57540/Home-Assistant-Neon-Cards).

## 🧱 How this repository is built

`dist/neon-solar-production-card.js` is the file HACS installs. It is built from the version running on the author's own Home Assistant, and the build stops if a local IP address or a token is found. That working copy is not published; bugs and suggestions are welcome as issues. Code comments are in French.

---

## 🐾 Support this project

If you enjoy these cards, please consider donating to **Quatre Pattes**, an animal rescue organization.

[![Sauver des animaux](https://img.shields.io/badge/🐾%20Sauver%20des%20animaux-Faire%20un%20don-ff69b4?style=for-the-badge)](https://www.four-paws.org/)

> 💛 No need to support me — just help the animals. Thank you!

---

## 🤝 Contributing

1. Fork the repo
2. Create your branch: `git checkout -b feature/my-card`
3. Commit and push
4. Open a Pull Request

---

## 📄 License

[MIT License][license-url]

[hacs-badge]: https://img.shields.io/badge/HACS-Custom-orange.svg?style=for-the-badge
[hacs-url]: https://hacs.xyz
[release-badge]: https://img.shields.io/github/v/release/cerealkiller57540/neon-solar-production-card?style=for-the-badge
[release-url]: https://github.com/cerealkiller57540/neon-solar-production-card/releases
[validate-badge]: https://img.shields.io/github/actions/workflow/status/cerealkiller57540/neon-solar-production-card/validate.yml?branch=main&label=HACS&style=for-the-badge
[validate-url]: https://github.com/cerealkiller57540/neon-solar-production-card/actions/workflows/validate.yml
[license-badge]: https://img.shields.io/github/license/cerealkiller57540/neon-solar-production-card?style=for-the-badge
[license-url]: LICENSE
