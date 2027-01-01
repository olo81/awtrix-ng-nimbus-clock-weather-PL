# NimbusPL 🕒🌦️🚨

**A feature-packed clock for AWTRIX NG / AWTRIX Light on a 52×16 matrix (e.g. Ulanzi TC002).**

A fork of the popular **Nimbus** app with a tear-off calendar, all **25 Open-Meteo WMO weather states** with pixel icons and animations, **PM2.5** with an alarm threshold, **atmospheric pressure** (biomet), **wind gusts**, **moon phase**, room readings (MQTT / sensor), optional **Airly** or **MQTT** data sources, and emergency warnings from **Meteoalarm (IMGW)** or **SOiA (RCB — alarm.gov.pl)**.

Available in **PL, EN, DE, ES, PT** — each with its own menu and descriptions. Every variant has Meteoalarm (IMGW); the **Polish** version additionally offers a separate **SOiA (RCB)** panel and county-level (TERYT) localization.

---

## ✨ Key features

- 🎨 **One `kartka` face** — tear-off calendar, time at the top edge, carousel tile on the left. No pointless choices.
- 🌦️ **Full-resolution weather** — every Open-Meteo WMO code with its own icon (including **night versions with the moon**), animated precipitation and descriptions in your language (purple text under the icon, scrolling when long). Freezing precipitation shows a **figure in a red jacket that enters, slips, falls, gets up and walks off screen** 🧊.
- 🌬️ **Wind gusts** — a red-and-white waving flag + the speed (appears only above the configured threshold).
- 🍃 **PM2.5** — a tile colored by level (green → yellow → orange → red → purple → navy), shown only above the configured threshold (default 30 µg/m³). From Open-Meteo by default, optionally **Airly** or **MQTT**.
- ⛅ **Pressure with biomet** — the value and `hPa` colored by impact on wellbeing: 🟢 green (favourable), 🟡 yellow (moderate), 🔴 red (very unfavourable) — based on the value and its 24 h change. Below the time, the daily change (e.g. `+25`) with a trend arrow ↑/↓.
- 📡 **Airly / MQTT** — temperature and PM2.5 can override Open-Meteo (priority: **MQTT > Airly > Open-Meteo**); Airly refresh is configurable (15 min is optimal for a free account).
- 🌙 **Moon phase** — a terminator icon on a black tile, refreshed at 00:00, 06:00, 12:00 and 18:00.
- 🌅 **Day length** — a carousel tile with a green `DAY` and yellow `LEN` label, a value like `11h 25min` (purple digits, blue `h`/`min`), the **daily change in minutes and seconds** (`+1m30s` green / `-45s` red) and a 24 h bar (yellow sunrise–sunset segment + a 1 px red dot for the current time).
- 🚨 **Meteoalarm (IMGW)** — weather warnings with the hazard time, taking over the carousel every few minutes (separate frequency before and during the hazard), with a `METEOALARM` tile. Polish version: county auto-detected from coordinates (or set by TERYT). EN/DE/ES/PT: country-wide highest active alert.
- 🚨 **SOiA (RCB)** — a **separate carousel panel** for public emergency alerts from alarm.gov.pl (fire, flood, storm, air-raid, etc.), with an **`ALERT RCB`** tile. **Colors by priority**: P1/P2 red, P3 orange, P4 yellow. **Important threats (P1/P2) are shown immediately and re-displayed at a faster, configurable interval.** Polish version only, filtered to your county.
- 🎛️ **12-panel carousel with numbers** — every panel has its own switch, and the order is set by entering the panel numbers separated by commas.
- 💡 **Auto brightness** — brightness based on sunrise/sunset (min/max sliders) + an elevated brightness when MQTT (Home Assistant) reports the light is on.
- 📡 **Failure cards** — when WiFi or MQTT (Home Assistant) is down, an alarm card appears (red `NO WIFI` / blue `HA OFFLINE`) with a large logo, and cards that depend on the unavailable service are removed from rotation.
- 🧹 **Wiper effect** — a bar cleans the matrix every 5 minutes.

## 📸 Preview

| Carousel | Meteoalarm (IMGW) | Moon phase |
| :---: | :---: | :---: |
| ![Carousel](https://raw.githubusercontent.com/olo81/awtrix-ng-nimbus-clock-weather-PL/main/docs/demo-carousel.gif) | ![Meteoalarm](https://raw.githubusercontent.com/olo81/awtrix-ng-nimbus-clock-weather-PL/main/docs/meteoalarm.gif) | ![Moon](https://raw.githubusercontent.com/olo81/awtrix-ng-nimbus-clock-weather-PL/main/docs/moon.gif) |

All weather states: [animations](https://github.com/olo81/awtrix-ng-nimbus-clock-weather-PL/tree/main/docs) (the `weather-*.gif` files in the repository).

## 🚀 Installation

Pick a language and upload the file to the clock's `/apps/` directory (Web panel → Files, or FTP/Samba), then restart the apps:

| Language | File | Alerts |
| :--- | :--- | :---: |
| 🇵🇱 Polski | [nimbus-tc002-PL.ax](https://raw.githubusercontent.com/olo81/awtrix-ng-nimbus-clock-weather-PL/main/dist/nimbus-tc002-PL.ax) | ✅ IMGW + SOiA (county) |
| 🇬🇧 English | [nimbus-tc002-en.ax](https://raw.githubusercontent.com/olo81/awtrix-ng-nimbus-clock-weather-PL/main/dist/nimbus-tc002-en.ax) | ✅ IMGW (country) |
| 🇩🇪 Deutsch | [nimbus-tc002-de.ax](https://raw.githubusercontent.com/olo81/awtrix-ng-nimbus-clock-weather-PL/main/dist/nimbus-tc002-de.ax) | ✅ IMGW (country) |
| 🇪🇸 Español | [nimbus-tc002-es.ax](https://raw.githubusercontent.com/olo81/awtrix-ng-nimbus-clock-weather-PL/main/dist/nimbus-tc002-es.ax) | ✅ IMGW (country) |
| 🇵🇹 Português | [nimbus-tc002-pt.ax](https://raw.githubusercontent.com/olo81/awtrix-ng-nimbus-clock-weather-PL/main/dist/nimbus-tc002-pt.ax) | ✅ IMGW (country) |

In the app settings, enter your latitude and longitude (`Lat`, `Lon`) — they drive weather, PM2.5, pressure, Airly and (in the Polish version) the automatic Meteoalarm/SOiA county. To receive alerts, enable **`9. Meteoalarm`** (IMGW) and/or **`12. SOiA (RCB)`** in the *Carousel* tab. Want Airly data? Enter the `Airly API key` (api.airly.eu) in the *Weather & Air* group.

## ⚙️ Key settings

- **Carousel**: panel switches `1. Weather` … `11. Day length`, the `Order (numbers)` field (e.g. `1,2,3,4,5,6,7,8,9,10,11`), panel durations, `Wind gust threshold`, `PM2.5 threshold`.
- **Weather & Air**: coordinates, `TERYT county` (PL only; empty = auto), `Alert source` (IMGW / SOiA / Oba), message duration, re-display frequency (during/before the hazard and for important P1/P2 alerts), `Airly API key`, `Airly refresh`, `MQTT: Outside temperature`, `MQTT: PM2.5`.
- **Room**: MQTT topics for room temperature and humidity (e.g. Home Assistant).

## 👤 Authors

- **AkdM** — the original Nimbus for AWTRIX.
- **olo81** — Polish localization, IMGW Meteoalarm, SOiA (RCB), PM2.5, wind gusts, moon, pressure biomet, day length, Airly/MQTT, language variants and the rest of the extensions.

Open source (MIT). Repository: [github.com/olo81/awtrix-ng-nimbus-clock-weather-PL](https://github.com/olo81/awtrix-ng-nimbus-clock-weather-PL)
