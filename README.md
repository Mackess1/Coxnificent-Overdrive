<p align="center"><img src="https://raw.githubusercontent.com/Mackess1/Coxnificent-Overdrive/main/android-app/docs/images/icon.png" width="110" alt="Overdrive Mobile app icon"></p>

<h1 align="center">Overdrive Mobile</h1>

<p align="center"><b>A native Android app for controlling and monitoring your BYD through
<a href="https://github.com/yash-srivastava/Overdrive-release">OverDrive</a>.</b><br>
Live Home screen in 16 styles, 57 themes, home-screen widgets, Find my car, live cameras, clips, charging and tyre alerts.</p>

<p align="center">
  <a href="https://github.com/Mackess1/Coxnificent-Overdrive/tree/main/android-app/release"><b>⬇️ Download the latest APK</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/Mackess1/Coxnificent-Overdrive/blob/main/android-app/docs/install.md">Install guide</a> &nbsp;·&nbsp;
  <a href="https://github.com/Mackess1/Coxnificent-Overdrive/tree/main/android-app">All features and guides</a> &nbsp;·&nbsp;
  <a href="https://github.com/Mackess1/Coxnificent-Overdrive/blob/main/android-app/CHANGELOG.md">What's new</a>
</p>

<p align="center"><img src="https://raw.githubusercontent.com/Mackess1/Coxnificent-Overdrive/main/android-app/docs/images/styles.png" width="760" alt="Home styles: Classic, Hero, Cards, Tesla, BYD and Sport"></p>
<p align="center"><img src="https://raw.githubusercontent.com/Mackess1/Coxnificent-Overdrive/main/android-app/docs/images/styles-more.png" width="900" alt="More Home styles: Gauge, Zen, Blueprint, Terminal, Bento, Glance, Key fob, Rings, HUD and Story"></p>

| | |
|---|---|
| **Home styles** | 16 layouts, with a swipe-through preview. [Guide](https://github.com/Mackess1/Coxnificent-Overdrive/blob/main/android-app/docs/styles.md) |
| **Themes** | 57 themes plus your own. [Guide](https://github.com/Mackess1/Coxnificent-Overdrive/blob/main/android-app/docs/themes.md) |
| **Widgets** | Eight home-screen widgets. [Guide](https://github.com/Mackess1/Coxnificent-Overdrive/blob/main/android-app/docs/widgets.md) |
| **Find my car** | Map, distance, walking time, flash & horn. [Guide](https://github.com/Mackess1/Coxnificent-Overdrive/blob/main/android-app/docs/find-my-car.md) |
| **Your car** | Nickname and your own car picture. [Guide](https://github.com/Mackess1/Coxnificent-Overdrive/blob/main/android-app/docs/your-car.md) |
| **Alerts** | Live charging progress and tyre pressure. [Guide](https://github.com/Mackess1/Coxnificent-Overdrive/blob/main/android-app/docs/notifications.md) |
| **Updates** | Tells you about new versions when you open the app. [Guide](https://github.com/Mackess1/Coxnificent-Overdrive/blob/main/android-app/docs/updates.md) |
| **Languages** | English, Español, Français, العربية |

<p align="center">
  <img src="https://raw.githubusercontent.com/Mackess1/Coxnificent-Overdrive/main/android-app/docs/images/widgets-2.png" width="560" alt="Home-screen widgets">
  &nbsp;
  <img src="https://raw.githubusercontent.com/Mackess1/Coxnificent-Overdrive/main/android-app/docs/images/find-my-car.png" width="200" alt="Find my car">
</p>

---

## 🏠 Home Assistant integration: Overdrive BYD MQTT

### Current release: v1.4.0

Home Assistant custom integration for BYD vehicle telemetry and controls through OverDrive MQTT.

### What v1.4.0 does

- Reads OverDrive telemetry from individual MQTT subtopics under `overdrive/vehicle/telemetry`.
- Keeps compatibility with aggregate JSON telemetry payloads.
- Creates Home Assistant sensors, binary sensors, and a device tracker.
- Filters known BYD/OverDrive invalid sentinel values instead of exposing them as real readings.
- Adds an explicit **Control topic** during setup.
- Publishes vehicle command buttons through native Home Assistant MQTT Discovery.
- Adds a safe **MQTT Control Test** button and result sensor for diagnostics.

### Default configuration

When adding the integration, use:

- **Name:** `BYD Vehicle`
- **Telemetry topic:** `overdrive/vehicle/telemetry`
- **Availability topic:** `overdrive/vehicle/telemetry/availability`
- **Control topic:** `overdrive/vehicle/telemetry`

The control topic is the base used to build OverDrive command topics such as:

```text
overdrive/vehicle/telemetry/windows_all/set
overdrive/vehicle/telemetry/climate/mode/set
overdrive/vehicle/telemetry/tailgate/set
```

### Controls

v1.4.0 publishes controls as native Home Assistant MQTT Discovery button entities. They appear on the MQTT integration as the device **BYD Vehicle Controls**.

Examples include climate on/off, windows, tailgate, sunroof, sunshade, charging, mirrors, steering-wheel heat, lights, child lock, wireless charging, seat heat/ventilation, drive mode, regeneration, steering mode, and brake feel.

### MQTT Control Test

The **MQTT Control Test** button does not command the vehicle. It publishes `PING` to an integration-local MQTT loopback topic.

After pressing it, the **MQTT Control Test Result** sensor should show:

```text
received: PING
```

If this works but vehicle controls do not, Home Assistant and the MQTT broker are working and the remaining issue is the OverDrive command topic/payload or OverDrive vehicle-control configuration.

### Installation

#### HACS

Add the repository as a custom **Integration**, install it, and restart Home Assistant.

#### Manual

Copy:

```text
custom_components/overdrive_byd
```

into:

```text
/config/custom_components/
```

Then restart Home Assistant.

If upgrading from an older version and the setup form does not show **Control topic**, remove and re-add the integration after restarting.

### OverDrive requirements

For vehicle commands, enable the relevant MQTT/Home Assistant discovery and vehicle-control options in OverDrive so it subscribes to the `/set` command topics.

### License

MIT.
