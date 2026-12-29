<h1 align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/silenthooligan/localsky/main/docs/assets/brand/wordmark-dark.svg"><img src="https://raw.githubusercontent.com/silenthooligan/localsky/main/docs/assets/brand/wordmark-light.svg" alt="LocalSky" width="380"></picture><br>for Home Assistant OS</h1>
<p align="center"><strong>Run LocalSky alongside Home Assistant.</strong></p>
<p align="center"><a href="https://localsky.io/docs/home-assistant-app">Installation guide</a> · <a href="https://demo.localsky.io">Try LocalSky</a> · <a href="https://github.com/silenthooligan/localsky#readme">Main project</a></p>

This app installs the LocalSky server on your Home Assistant OS machine. It includes the weather dashboard, irrigation engine, history, and setup wizard, with access from the Home Assistant sidebar.

LocalSky uses your weather, soil, and watering history to plan each zone's next run. You can also use it for weather alone.

[![Latest release](https://raw.githubusercontent.com/silenthooligan/localsky/main/docs/assets/badges/release.svg)](https://github.com/silenthooligan/localsky-apps/releases/latest)

**New in 1.2:** metric or imperial in every reading, reason and notification, a nightly backup made by itself, a morning's watering that goes on after a restart, ESPHome devices as sprinkler controllers, settings that work as soon as you save them, setup that starts from **Open web UI** and ends on a running dashboard, with a short way for weather only, a calmer interface in plain words, **Send test notification** for ntfy and Slack, encrypted MQTT, your own certificate authority, and rain gauges that reset at a set time such as 09:00. The radar is drawn over the map again, and the server keeps its pictures for every device. [What changed](localsky/CHANGELOG.md)

## Install

[![Add the LocalSky app repository](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsilenthooligan%2Flocalsky-apps)

1. Add this repository to **Settings → Apps → App store → Repositories**:
   `https://github.com/silenthooligan/localsky-apps`
2. Install **LocalSky**, then start it.
3. Choose **Open web UI** and follow setup. It opens at the first step, and LocalSky starts with your settings when you finish.

Supported architectures: **amd64** and **aarch64**. The app needs port **8090** available on the host.

Running Home Assistant Container? Install the [LocalSky Docker container](https://localsky.io/docs/getting-started) on a reachable host instead. Existing Supervised installations with an app store can also use this package.

## App or integration?

| Package | Its job |
|---|---|
| **This app** | Runs the LocalSky server and web interface |
| **[LocalSky integration](https://github.com/silenthooligan/localsky-ha#readme)** | Adds LocalSky weather, sensors, valves, and actions to Home Assistant. Install it from **Settings → Marketplace** (HACS before Home Assistant 2026.11) |

Install the companion integration if you want LocalSky entities in dashboards and automations. It connects to this app or to a LocalSky server running elsewhere.

## Weather and devices

Connect supported stations and controllers directly, or use HA weather sensors through passthrough. The default `home_assistant` app option enables the Supervisor connection without a separate HA token.

MQTT brokers, including Home Assistant's Mosquitto app, can be reached with or without encryption. For a certificate from your own authority, name its file in the `extra_ca_certs` option.

For Tempest, choose which application receives the local UDP feed. If HA's WeatherFlow integration already receives it, LocalSky can use the HA readings.

[App configuration and networking →](localsky/DOCS.md)

## Data and updates

The app keeps configuration and history in its persistent data directory. Home Assistant backups include that data; LocalSky also offers its own backup download.

Update through the app store after reviewing the release notes. The app, the [LocalSky integration](https://github.com/silenthooligan/localsky-ha#readme) and the [server](https://github.com/silenthooligan/localsky#readme) share one version number; update the app and the integration together. Verify zone bindings and run limits before enabling automatic watering.

Every release is built natively for amd64 and arm64 from the published server image. Both must start, answer health checks, serve the interface, run without root and pass a security scan before the app store offers them.

[App guide](localsky/DOCS.md) · [LocalSky documentation](https://localsky.io/docs/) · [Report a packaging issue](https://github.com/silenthooligan/localsky-apps/issues)
