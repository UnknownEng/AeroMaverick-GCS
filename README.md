<p align="center"><img src="media/banner.png" alt="AeroMaverick GCS by Maverick Technologies" width="100%"></p>

<h1 align="center">AeroMaverick GCS</h1>
<p align="center"><b>One ground station. Every drone. Every screen.</b><br>
by <a href="https://maverick-technologies.vercel.app">Maverick Technologies</a></p>

<p align="center">
  <a href="https://github.com/UnknownEng/AeroMaverick-GCS/releases/latest"><b>⬇ Download for Windows</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/UnknownEng/AeroMaverick-GCS/releases/latest"><b>⬇ Download for Android</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/UnknownEng/AeroMaverick-GCS/releases/download/v1.1.0/AeroMaverick-GCS-1.1-Whats-New-4K.mp4"><b>▶ What's new in 1.1 (4K)</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/UnknownEng/AeroMaverick-GCS/releases/download/v1.0.1/AeroMaverick-GCS-Pitch.mp4">▶ Pitch video (2 min)</a> &nbsp;·&nbsp;
  <a href="https://github.com/UnknownEng/AeroMaverick-GCS/releases/download/v1.0.1/AeroMaverick-GCS-Full-Demo.mp4">▶ Full demo (5 min)</a> &nbsp;·&nbsp;
  <a href="https://github.com/UnknownEng/AeroMaverick-GCS/releases/download/v1.0.1/AeroMaverick-GCS-Full-Demo-4K.mp4">▶ Full demo in 4K</a>
</p>

<p align="center"><img src="media/preview.gif" alt="AeroMaverick GCS in action" width="90%"></p>

AeroMaverick GCS is a professional ground control station for **PX4** and **ArduPilot** aircraft, rovers, boats and subs. It
combines the depth of Mission Planner with the simplicity of QGroundControl. It connects **directly over MAVLink** or
**through MAVROS (ROS 1 and ROS 2)**, and the same engine runs on **Windows** and **Android**.

## What's new in 1.2: aeroplanes and VTOL

> **Out now for Windows and Android** – [release 1.2.0](https://github.com/UnknownEng/AeroMaverick-GCS/releases/tag/v1.2.0).
> **Coming from 1.1.1?** 1.2 uses a new licence key: send your Machine ID for a free replacement licence. On Android,
> uninstall 1.1.1 before installing 1.2. Details are in the release notes.

Full support for **fixed-wing aeroplanes** and **VTOLs** (QuadPlane, tiltrotor, tailsitter) on ArduPilot and PX4:

* **Fly:** airspeed HUD with wind arrow, VTOL state and a **LOW AIRSPEED / OVERSPEED** warning; aeroplane telemetry
  tiles; **Go around**, **Loiter here** with your own radius and direction, **VTOL RTL**; **Land** flies a proper
  landing approach; airspeed changes with stall protection.
* **Plan:** one-click **plane take-off into the wind** and **landing pattern** (approach, loiter down, land – with the
  glide slope shown); survey lanes spaced for the turn radius; a live **mission check** that warns about missions an
  aeroplane cannot fly (too steep, too tight, no landing, below stall speed, outside the fence).
* **Setup:** a **configuration check** that finds risky settings and fixes them in one click, an **aircraft layout**
  picker (conventional, flying wing, V-tail, twin motor), a new **Tuning** tab with AutoTune, and a **preflight
  checklist** for every vehicle type.

Details are in the [user guide](docs/USER_GUIDE.md#8-aeroplanes-and-vtol-new-in-12).

## What's new in 1.1

<p align="center"><a href="https://github.com/UnknownEng/AeroMaverick-GCS/releases/download/v1.1.0/AeroMaverick-GCS-1.1-Whats-New-4K.mp4"><img src="media/whats-new-1.1.jpg" alt="Watch: What's new in AeroMaverick GCS 1.1 (4K video)" width="80%"></a></p>

Multi-vehicle **swarms** (centralised formations and decentralised onboard follow), **Python and Lua scripting**, **flight
log analysis**, **live camera video**, setup for **every vehicle type** with a **custom frame editor**, **terrain
following**, a **DroneCAN inspector** and **firmware installation**. Watch the 4-minute video above, or read the
[release notes](https://github.com/UnknownEng/AeroMaverick-GCS/releases/tag/v1.1.0).

## Highlights

| | |
|---|---|
| **Connect** | MAVLink 2 over UDP, TCP, serial, USB telemetry radios and **USB-OTG on phones**, or **MAVROS** on ROS 1 / ROS 2 via rosbridge. PX4 vs ArduPilot and the vehicle type are detected automatically. |
| **Fly** | Satellite / street / topo maps, artificial horizon HUD, 15 live telemetry tiles, one-tap arm, takeoff, mission, hold, RTL and land, *go to here*, ROI, set home, joystick control, emergency stop. |
| **Plan** | Click-to-add waypoints, 20+ mission commands, **survey grid generator**, **geofence**, **rally points**. Opens and saves QGroundControl `.plan` and Mission Planner `.waypoints` files. |
| **Parameters** | The official PX4 and ArduPilot documentation is built in: descriptions, units, ranges, dropdowns, bitmask editor and defaults. Values are checked against type and range before they are written. Load files with a diff preview; save `.params` / `.param`. |
| **Setup** | Gyro, accelerometer (incl. ArduPilot 6-position), compass with progress, level, baro, airspeed, **radio calibration** and trim, ESC calibration, RC and servo monitors, motor test, failsafe quick settings. |
| **Every vehicle type** | Guided setup pages for **multicopters, planes, VTOLs (QuadPlane, tiltrotor, tailsitter), rovers, boats and subs** on ArduPilot and PX4; servo / motor **output mapping**; a **custom frame geometry editor** (PX4 control allocation, ArduPilot scripted frames); VTOL transitions and VTOL missions. |
| **Swarm** | Many vehicles at once: **centralised** formations steered by the GCS, **decentralised** onboard follow (ArduPilot FOLLOW / PX4 Follow-Me with position relay), staggered group take-off, survey areas split between vehicles, separation monitor. |
| **Scripting** | Run **Python scripts** that fly the vehicle (live output, Stop anytime, errors shown with the line), and upload **ArduPilot Lua** scripts to the flight controller. |
| **Logs** | Download logs from the vehicle; open ArduPilot `.bin`, PX4 `.ulg` and `.tlog`; **automatic flight health check**; zoomable graphs of any field; flight path map. |
| **Video** | RTSP, UDP H.264 / H.265 and MPEG-TS camera video in the Fly view, photo and MP4 recording; RTSP / HLS on Android. |
| **Terrain** | SRTM elevation, mission terrain profile with clearance warnings, terrain following for any autopilot, terrain data served to ArduPilot. |
| **CAN & firmware** | DroneCAN device inspector (node list, node parameters, restart) and one-click PX4 / ArduPilot firmware install with board check and verification. |
| **Analyze** | Colour-coded message log, live MAVLink inspector, automatic `.tlog` telemetry recording. |
| **Licensing** | Offline, hardware-locked, cryptographically signed licences, in Basic, Pro and Enterprise editions. |
| **Updates** | The app tells you when a new version is out (from 1.0.1). |

## Screenshots

| Fly | Plan |
|---|---|
| ![Fly view](media/fly.jpg) | ![Plan view](media/plan.jpg) |
| **Parameters** | **Setup & calibration** |
| ![Parameters](media/parameters.jpg) | ![Setup](media/setup.jpg) |
| **Analyze** | **Licence activation** |
| ![Analyze](media/analyze.jpg) | ![Licence](media/licence.jpg) |

**Android**

![Android app](media/android.png)

## Download & install

Go to **[Releases](https://github.com/UnknownEng/AeroMaverick-GCS/releases/latest)**:

| File | Platform |
|---|---|
| `AeroMaverick-GCS-Windows.zip` | Windows 10 / 11 (64-bit). Unzip it and run `AeroMaverick GCS.exe`. Nothing to install. |
| `AeroMaverick-GCS-1.2.0.apk` | Android 8.0+ (64-bit phones / tablets). Open it on the phone and allow "install unknown apps". |
| `SHA256SUMS.txt` | Checksums to verify your download |

Then:

1. Start the app. The licence screen shows your device's **Machine ID**.
2. Send the Machine ID to Maverick Technologies to get your licence key.
3. Paste the key (or load the `.lic` file) and press **Activate**.

The full guide, including connection setups for SITL, Pixhawk USB, SiK/RFD radios, Wi-Fi and MAVROS, is in **[docs/USER_GUIDE.md](docs/USER_GUIDE.md)**.

## Editions

| | Basic | Pro | Enterprise |
|---|:-:|:-:|:-:|
| MAVLink (UDP / TCP / serial / USB-OTG) | ✔ | ✔ | ✔ |
| Fly, Plan, Parameters | ✔ | ✔ | ✔ |
| MAVROS (ROS 1 / ROS 2) | | ✔ | ✔ |
| Survey, geofence & rally | | ✔ | ✔ |
| Flight logs & graphs, video, firmware install | ✔ | ✔ | ✔ |
| Setup & calibration, MAVLink inspector, joystick | | ✔ | ✔ |
| Scripting (Python + Lua), terrain, CAN / DroneCAN | | ✔ | ✔ |
| Multi-vehicle & swarm (centralised + decentralised) | | | ✔ |

For licences, pricing and support, visit **[maverick-technologies.vercel.app](https://maverick-technologies.vercel.app)**.

## Quality

Every build runs **300+ automated end-to-end checks** against simulated PX4 and ArduPilot vehicles and simulated MAVROS
(ROS 1 + ROS 2). They cover every connection type, every calibration including the radio, RC inputs and joystick
flying, every parameter type, missions, geofence and rally points, the full flight sequence and licence security, on
both Windows and Android.

It is also verified against the **real autopilot firmware**: ArduCopter and PX4 running as SITL, over direct MAVLink and
through a real **ROS 2 MAVROS** with rosbridge. That covers parameters, calibrations, missions, geofence, rally points and
complete flights (takeoff, go-to, mission, RTL, landing), plus a simulated RC transmitter: radio calibration, flying on
the sticks, joystick override and the radio failsafe. Version 1.1 adds real-firmware tests for ArduPlane (fixed-wing),
QuadPlane VTOL transitions, Rover, a 3-copter swarm (formation and onboard follow), real Lua scripts, real log download,
terrain served to ArduPilot, a custom frame flown from the geometry editor, and a real AP_Periph DroneCAN node.

> ⚠️ **Safety.** Unmanned aircraft are dangerous. Always do a props-off bench test after changing parameters or
> calibrating, and fly within the law and your local regulations.

---

<p align="center">
<b>AeroMaverick GCS</b> is a product of <b>Maverick Technologies</b>.<br>
© 2026 Maverick Technologies. All rights reserved. See <a href="LICENSE">LICENSE</a>.<br>
The source code is proprietary and is not published in this repository.
</p>
