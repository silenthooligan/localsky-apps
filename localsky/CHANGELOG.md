# Changelog

## 1.2.5

- **A restart no longer ends the morning's watering.** LocalSky goes on with what was still owed, and no zone gets more than the plan gave it.
- **A backup every night by itself.** The newest three are kept. **Settings > Advanced > Backup and restore** shows the last one and has **Download** beside it. Home Assistant backups leave these copies out, so they do not grow.
- **ESPHome devices water directly**, without MQTT, and Rachio runs from the time LocalSky was off are added to History.
- **Weather sources, controllers and zones work as soon as you save them.** A restart is asked for only when an old controller does not confirm that its valves are closed, or when the location changes.
- **Removing** a weather source, a Home Assistant bridge, a zone or a soil probe happens at once and can be undone, with its saved password and its readings.
- **Connect this device** for push alerts works from the first start.
- A valve counts as closed only when its controller has confirmed it, also over MQTT, and a controller that does not answer says **Offline**.
- Phones: pages open sooner and hold still while they load, and every button is large enough for a finger.
- The integration installs from the Home Assistant Marketplace. The guide says what to do if you come from HACS.

## 1.2.4

A new installation starts from **Open web UI**: the first setup step opens in Home Assistant, and LocalSky starts by itself with your settings at the end, without a restart by hand. Setup has a short way for weather only and shows the free weather services for the place you picked. LocalSky says when a sprinkler controller or every weather source has gone silent, since when, and what that means for watering. A home without a weather station or sprinklers no longer sees empty cards. History and Devices show their rows at once, also on a phone, and on wide screens what belongs together stands together. Stored sensor readings take about a tenth of the space, also in Home Assistant backups; the ones you have are moved in the background after the update.

## 1.2.3

Pages open with their values in them, also on a phone that is still downloading the app, and the app is about half as large to download. An open page keeps one connection to the server instead of three, so a third open tab no longer waits for good. The server keeps the animated radar's pictures and shares them with every device, so several tablets no longer use up the radar source's request limit; Home Assistant backups leave them out. In Australia, the Bureau of Meteorology's radar is a second source for the map. A deleted rule, restriction or schedule comes back with Undo, and every settings page saves the same way. A reading no source reports is unknown in Home Assistant instead of 0.

## 1.2.2

Send test notification for ntfy and Slack, an ntfy access token in Settings, your own certificate authority through the new `extra_ca_certs` option, encrypted MQTT (TLS), rain gauges that reset at a set time such as 09:00, the radar drawn over the map again with a loop that no longer goes blank after a few zooms, Settings Devices in three plain views with every weather service listed, every notification channel on one page, a calmer interface and calmer dark themes, map answers kept across a restart, and History that opens faster.

## 1.1.3

Remove probe that holds for a soil sensor its origin still offers, a Removed probes list with Show again under Settings, Sensors, the restart notice kept in view after Go to restart in setup, and the libz-sys, quinn-udp and rustix security updates.

## 1.1.2

Humidity as its own MQTT reading, every mapped reading on the Devices card, switched-off controllers shown with an On/Off switch, zone lists in the source editor, clearer OpenWeather subscription text, and removal of the old Home Assistant node after an Identity change.

## 1.1.1

Soil probe labels by topic, Home Assistant MQTT availability check, a Current conditions card without a Tempest, every weather reading in MQTT subscriptions, and a bundled SQLite security update.

## 1.1.0

Multiple soil probes per zone, aggregation, per-probe freshness and exclusion, retained MQTT handling, and location-search improvements.

## 1.0.2

LocalSky 1.0.2: global day/night and cloud conditions, timezone and polar sunrise fixes, fresher derived weather readings, and clearer weather evidence. Both native architectures pass startup and security checks before this update is offered.

## 1.0.1

LocalSky 1.0.1 with per-device notification settings: choose which alerts each phone or browser receives, set quiet hours, and opt into a daily watering outlook. API 2.4.0.

## 1.0.0

Stable 1.0.0 with Quick Run, app-wide watering progress and Stop, Field Green and Classic Blue themes, searchable settings, improved setup and HAOS ingress fixes. Includes unreleased 0.9.4 work; API 2.4.0.

## 0.9.3

Packages LocalSky 0.9.3: current demo history, read-only setup messaging, theme-aware radar, and corrected dry-run controller state.

## 0.9.2

Packages LocalSky 0.9.2 with HA bulk-state recovery and structured operation diagnostics.

## 0.9.1

Packages LocalSky 0.9.1 with forecast models, window queries, archive and irrigation fixes.

## 0.9.0

Packages LocalSky 0.9.0: shared weather decisions, HA WeatherFlow input, rain-aware planning, daily history and restart recovery.

## 0.8.1

Tracks LocalSky 0.8.1. The zone editor opens where you clicked it, adding a zone opens a dialog instead of a form below the fold, and the watering-targets notice no longer implies something is unfinished.

## 0.8.0

Tracks LocalSky 0.8.0. Every zone shows its real soil deficit, and a new soil scheduling model waters each zone by its own soil instead of a weekly quota. A sandy yard no longer skips a whole week of watering after one storm.

## 0.7.22

Zones now say why they are not watering, the soil deficit no longer shows a number nothing measured, and Home Assistant helpers are migrated into LocalSky's own settings.

## 0.7.21

Zones now bind to a controller zone you pick from a list, so the names in LocalSky and in your controller app no longer have to match. Existing bindings are carried over automatically. A scan can bind several zones at once, the bound zone is shown on the zone, and a zone nothing can water now says so instead of failing silently.

## 0.7.20

Zones on a cloud controller start again: a station number typed into a zone could overwrite the zone id the controller scan found, so the app asked the vendor to run a zone that does not exist. A start that fails now names the reason, and when a zone is not matched to a controller zone it shows the controller's zone list and the two ways to fix it.

## 0.7.19

Settings and navigation clarity: the restart notice stays on screen while you work, scan results open and scroll into view, unsaved changes are flagged on the save button, and the Zones navigation entry shows how many zones have tuning suggestions.

## 0.7.18

Scan zones in the controller editor now fills the zone map, zones imported through the setup wizard work on Rachio, Hydrawise, B-hyve, and Rain Bird, and Rachio gets live running state with API-budget-friendly polling. Stopping a Rachio zone stops all watering on the device (its API has no per-zone stop); the app says so when it happens.

## 0.7.17

Watering sessions are now sized by a real weekly water balance: rain that already fell, watering already done, and a forecast credit corrected against your yard's own history all count toward the weekly target, so sessions shrink or skip when the week is already covered. Installs without a rain gauge fall back to weather-source data with the source named. Tuning suggestions can be snoozed for 30 days or dismissed permanently, which also silences the weekly notification.

## 0.7.16

Set each zone's own maximum run time, with a confirmation step and a notification when raising it past 60 minutes. Tuning suggestions now offer to raise the run limit before splitting sessions, pause while a watering restriction is active, and the tuning surfaces got a clearer look with suggestion badges on zone cards.

## 0.7.15

LocalSky now watches your zones for a week or two and hands you plain-language tuning suggestions with a one-click apply: session splits when a duration cap is shorting a zone, soil texture when a probe disagrees with the model, your real sprinkler rate measured from probe readings, and an honest scorecard of its rain-skip calls.

## 0.7.14

Values LocalSky never measured now read as unknown instead of a fabricated number (water level, ET0 during outages, precipitation probability, and more), unlocated installs no longer show another city's weather, and Home Assistant only gets sensors your install can actually feed.

## 0.7.13

Setup wizard cloud toggles now save to the setup draft and apply when setup finishes; failed settings loads show the server's reason. Full notes: https://github.com/silenthooligan/localsky/releases/tag/v0.7.13

## 0.7.12

A refused settings save now names the failing validation rules instead of a bare config_invalid code, and precipitation probability becomes a sensor. Full notes: https://github.com/silenthooligan/localsky/releases/tag/v0.7.12

## 0.7.11

Packages LocalSky v0.7.11. Hourly forecasts now reach Home Assistant; no add-on changes.

## 0.7.10

Lightning fixes: the one-hour strike counter now decays after a storm (a stuck counter left 'strikes above 0' automations silent), the average strike distance reports unknown instead of 0 when no strikes were detected, and a new last-strike distance sensor persists between strikes. Full notes: https://github.com/silenthooligan/localsky/releases/tag/v0.7.10

## 0.7.9

Interleaving on by default with a wizard water-supply question, cycle-and-soak settings apply without a restart, sign-in via an authenticating reverse proxy, new Engine settings page. Full notes: https://github.com/silenthooligan/localsky/releases/tag/v0.7.9

## 0.7.8

ET0 unit fix (displayed and projected ET read 25x low on the default forecast source), opt-in cycle interleaving across zones, and timezone-correct day boundaries for containerized deployments. Full notes: https://github.com/silenthooligan/localsky/releases/tag/v0.7.8

## 0.7.5

LocalSky 0.7.5: in-app restart for restart-required changes, Ecowitt gateway login in the source editor (enables gateway-side probe removal), source-ranking self-repair, and removed probes no longer linger as offline.

## 0.7.4

LocalSky 0.7.4: in-place soil-probe management, HA ingress write fixes (wizard and settings saves from the sidebar now work), fresh-install Settings fix, and a major sensors/devices query performance win.

## 0.7.3

LocalSky 0.7.3: one-click soil-probe removal (including Ecowitt gateway unregistration), and a fix for in-app navigation 404s when LocalSky is opened from the Home Assistant sidebar (ingress). No breaking changes.

## 0.7.2

Forecast failover chain, condition-aware dashboard, and extended weather data.

## 0.7.0

Per-reading backup chains, unified source list, display units, cloud-first setup, smarter rain-skip safety.

## 0.7.0

Per-reading backup chains, unified source list, display units, cloud-first setup, smarter rain-skip safety.

## 0.5.0-beta.1

First-class DIY/ESP32 controllers (HTTP or MQTT), sticky overrides, wind-gust forecast, PWA reliability fix.

## 0.4.0-beta.3

Fix the addon so it starts on the non-root base image (the initial 0.4.0-beta.3 addon crash-looped at startup).

## 0.4.0-beta.3

Packages LocalSky v0.4.0-beta.3: security fixes and hardening.

## 0.4.0-beta.2

Packages LocalSky v0.4.0-beta.2: flow metering, a first-class Sensors view, point-and-click data-source setup, built-in docs and in-app help, plus setup-wizard fixes (license acceptance and notification choices now persist).

## 0.4.0-beta.1

Packages LocalSky v0.4.0-beta.1.

## 0.3.0-beta.2

LocalSky 0.3.0-beta.2: the UI now embeds in the Home Assistant sidebar (ingress), and fresh installs start with a clean zone list and working push notifications.

## 0.3.0-beta.1

Initial Home Assistant App release, packaging LocalSky v0.3.0-beta.1.

- One-click install from the LocalSky app repository
- Automatic Home Assistant connection through the Supervisor, no long-lived
  token setup needed
- Setup wizard on first boot, web UI on port 8090
- LocalSky data is part of Home Assistant backups
- Web Push keys generated automatically on first boot
