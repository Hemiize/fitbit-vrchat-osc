<h1 align="center">
<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/images/title-light.svg">
  <img alt="Fitbit Air to VRChat" src="docs/images/title-dark.svg" width="451">
</picture>
</h1>

<p align="center">Show your live heart rate on your VRChat avatar from a Fitbit Air, with no phone app, no HypeRate or Pulsoid and no account.</p>

<p align="center">
  <a href="#what-you-need">What you need</a>
·
  <a href="#install">Install</a>
·
  <a href="#set-up-the-band">Set up the band</a>
·
  <a href="#avatar-parameters">Parameters</a>
·
  <a href="#obs-overlay">OBS overlay</a>
·
  <a href="#license-and-credit">License</a>
</p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: light) and (max-width: 640px)" srcset="docs/images/output-light-phone.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/images/output-light.svg">
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="docs/images/output-dark-phone.svg">
  <img alt="Log of the bridge: the band is paired, heart rate subscribed, OSC goes to 127.0.0.1:9000, then BPM readings from 78 to 83." src="docs/images/output-dark.svg" width="100%">
</picture>
</p>

A small program on your Windows PC reads the heart rate straight from the Fitbit Air over Bluetooth LE and sends it to VRChat via OSC. It runs as a tray icon, can start with Windows or SteamVR, and can also show the heart rate in the VRChat chatbox or as an OBS overlay.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: light) and (max-width: 640px)" srcset="docs/images/flow-light-phone.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/images/flow-light.svg">
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="docs/images/flow-dark-phone.svg">
  <img alt="The Fitbit Air sends the heart rate over Bluetooth LE to fitbit-osc on the PC, which passes it on to the VRChat avatar, the chatbox and an OBS overlay." src="docs/images/flow-dark.svg" width="100%">
</picture>
</p>

## What you need

| | |
| :--- | :--- |
| **Band** | A **Fitbit Air** (Google). This bridge is built and tested for the Fitbit Air only. |
| **Phone** | The **Google Health** app, once, to switch on heart-rate sharing on the band. After that the phone can stay in another room. |
| **PC** | Windows 10/11. Nothing else for the `.exe`; from source, Python 3.11 or newer. |
| **Bluetooth** | A real Bluetooth LE adapter. Tested and recommended: **TP-Link UB500** (Realtek RTL8761B, about €10). Cheap sticks that identify as *CSR8510 A10* are counterfeits and do not work reliably. |
| **VRChat** | OSC enabled, and an avatar with a heart-rate prefab (see [Avatar parameters](#avatar-parameters)). |

## Install

**The ready-made `.exe` (recommended).** Download `fitbit-osc.exe` from the [latest release](https://github.com/Hemiize/fitbit-vrchat-osc/releases/latest), put it in a folder of its own, and run it. A heart icon appears in the system tray. Windows SmartScreen may warn the first time because the file is not code-signed: *More info* → *Run anyway*.

**From source:**

```powershell
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
.\start.bat
```

If you use **VRCOSC** with its HypeRate or Pulsoid module, disable that module, or two programs write the same parameters.

## Set up the band

The Fitbit Air only broadcasts its heart rate while *heart-rate sharing* is on, a setting stored in the band itself. In **Google Health**, open your Fitbit Air, tap **Share heart rate** (Android: → **Get started**), and switch **Always visible** on.

| Setting | Effect |
| :--- | :--- |
| **Share heart rate** | The band advertises the Bluetooth Heart Rate Service. Without it the PC cannot see the band (`No band seen`). |
| **Always visible** | The band keeps sharing on its own, also when Google Health is closed. Switch it on. |

The band shares with one device at a time, so close any HypeRate/Pulsoid app and don't connect it to gym equipment at the same time. Pairing happens on the PC, not the phone; the bridge accepts the pairing request itself. `0 BPM` means the band is not on the wrist.

## Run

The tray icon is grey while no band is connected and red while the heart rate is flowing. Right-click for the menu: a status line, **Show in VRChat chatbox**, **OBS overlay**, **Open overlay in browser**, **Start with Windows**, **Start with SteamVR**, **Settings file**, **Open log**, **About** and **Quit**.

With sharing on and the band on your wrist you should see this within about 20 seconds:

```
fitbit-osc 1.1.0
Sending OSC to 127.0.0.1:9000 (port from OSCQuery once VRChat runs)
Scanning for band (is heart-rate sharing enabled on the band?)
Band seen: 5D:DC:7E:7B:6E:3C Fitbit Air RSSI -52
Pairing with 5D:DC:7E:7B:6E:3C
Heart rate subscribed
BPM 72
```

From then on the band is paired and every later start connects directly. Settings live in `config.json` next to the program (`ip`, `port`, `name`, `min`, `max`, `chatbox`, `overlay`, `overlay_port`); each one can also be given on the command line for a single run. A quick check without the band: run with `--demo`.

## Start with SteamVR

Tick **Start with SteamVR** in the tray menu. The bridge registers as a SteamVR overlay application with autostart and quits itself about 20 s after SteamVR closes. *Start with Windows* and *Start with SteamVR* can both be on; only one bridge ever runs at a time.

## OBS overlay

Switch **OBS overlay** on. The bridge serves a page at `http://127.0.0.1:8765/` showing a beating heart and the BPM on a transparent background; add it in OBS as a **Browser** source. Optional URL parameters set the size and colours. The page listens on your own PC only.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: light) and (max-width: 640px)" srcset="docs/images/overlay-light-phone.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/images/overlay-light.svg">
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="docs/images/overlay-dark-phone.svg">
  <img alt="The OBS overlay, a beating red heart with the heart rate next to it, and the avatar parameters VRChat gets at the same moment. The heart rate moves between 78 and 83." src="docs/images/overlay-dark.svg" width="100%">
</picture>
</p>

## Avatar parameters

The bridge sends several parameter families at once, so most heart-rate prefabs work out of the box. All addresses are `/avatar/parameters/<name>`.

| Name | Type | Value | Used by |
| :--- | :--- | :--- | :--- |
| `VRCOSC/Heartrate/Value` | int | BPM (0–255) | VRCOSC prefab |
| `VRCOSC/Heartrate/Normalised` | float | 0…1 | VRCOSC |
| `VRCOSC/Heartrate/Units`, `Tens`, `Hundreds` | int | digits | VRCOSC |
| `VRCOSC/Heartrate/Enabled` | bool | heart rate is live | VRCOSC |
| `HR`, `onesHR`, `tensHR`, `hundredsHR` | int | BPM / digits | HRtoVRChat_OSC |
| `HRPercent`, `FullHRPercent` | float | 0…1 / −1…1 | HRtoVRChat_OSC |
| `isHRConnected`, `isHRActive` | bool | connected / live | HRtoVRChat_OSC |
| `isHRBeat`, `HeartBeatToggle` | bool | toggles with each heartbeat | HRtoVRChat_OSC |

"Heart rate is live" turns off when no valid value arrived for 5 s, when the band reports 0 BPM, or when it disconnects. If your prefab uses other names, edit `hr_params()` in `fitbit_osc/protocol.py`.

No prefab yet? The bridge works out of the box with the official **VRCOSC Heartrate prefab** by VolcanicArts ([download](https://vrcosc.com/assets/files/VRCOSC-Heartrate-44bc3d431ee04ea4fe13c84162417987.unitypackage)). Install [VRCFury](https://vrcfury.com/download) and RED_SIM's free [Simple Counter Shader](https://www.patreon.com/posts/simple-counter-62864361), import it, drop the `Heartrate` prefab on your avatar and upload. It is not bundled here because it is VolcanicArts' work.

## How it works

The sequence mirrors the official HypeRate app (scan for service 0x180D, connect, enable notifications on 0x2A37) with its mistakes fixed: the packet is parsed per the Bluetooth spec, the band is paired deliberately (without it the Fitbit Air drops after 20–30 s), lost connections re-establish themselves, and the pairing is removed only when the band really changed address or keeps failing in plain sight.

Common snags — `No band seen`, pairing statuses, `0 BPM`, Bluetooth errors and OSC port issues — are covered in the troubleshooting table below.

<details>
<summary><b>Troubleshooting</b></summary>

| Symptom | What to check |
| :--- | :--- |
| `No band seen` | *Share heart rate* and *Always visible* on? Band on the wrist and awake? HypeRate/Pulsoid app closed? A real Bluetooth LE adapter? |
| `No band seen`, phone shows sharing | Toggle *Share heart rate* off and on for a fresh address; remove any stale *Fitbit Air* entry in Windows Bluetooth. |
| `Pairing status 19` / `2` | The band dropped or refused pairing; make sure nothing else holds it, toggle sharing, restart the bridge. |
| `Band reports 0 BPM` | Put the band on; the sensor needs skin contact. |
| `Bluetooth error … retrying in 10 s` | The adapter is gone or the radio is off; plug it back in. |
| Values arrive, avatar shows nothing | OSC enabled in VRChat? Prefab menu toggle on? Parameter names match? Test with `--demo`. |
| Connection drops every ~15 s | Almost always the adapter: try another USB port or a better one. |

</details>

## License and credit

Apache License 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). You may use, change and share this project, also commercially, **as long as you credit the author**: keep the `NOTICE` file and mention **hemiize** with a link to this repository in your README, release notes or the about screen. Changed files must say that you changed them.

*Deutsch: Du darfst das Projekt nutzen, ändern und weitergeben, auch kommerziell, solange du **hemiize** mit Link zu diesem Repository nennst und die `NOTICE`-Datei mitlieferst.*
