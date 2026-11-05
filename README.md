# Hi, I'm Spenser

I build things where hardware, firmware, and software meet. I'm based in Harrison, Arkansas, and I'm looking for a remote role in embedded systems, IoT, or automation software.

For four years I've worked in R&D, prototyping, and quality at a plastics manufacturer, where I wrote the ISO 9001 quality system and built automation, including a PLC and machine-vision inspection cell. At home, my homelab is where I learn by building. I just finished my A.S. in Computer Science (with honors) and am continuing toward a B.S.

## What I'm building

| Project | What it is | Status |
|---|---|---|
| [RoXaS](https://github.com/rotarybean/RoXaS) | A 2004 Mazda RX-8 show-car build with a private CAN bus, ESP32 nodes, a Raspberry Pi hub, and a locally hosted LLM for voice and diagnostics. | Design phase, firmware starting |
| [DoomCube](https://github.com/rotarybean/DoomCube) | An XYZprinting da Vinci rebuilt on Klipper with a custom power supply and a laser engraver in the same enclosure. | Built, documented |
| [RackMonitor](https://github.com/rotarybean/RackMonitor) | A composite CRT status display for a game-server box, fed by Prometheus node_exporter. | Working |
| [harrisonfd.live](https://github.com/rotarybean/harrisonfd.live) | A self-hosted dispatch radio monitor: RTL-SDR capture, Whisper transcription, keyword alerts, and a public web UI. | Live, tuning capture |
| [BeepyBoi](https://github.com/rotarybean/BeepyBoi) | An Arduino low-level alarm with a proximity sensor, relay, and a five-minute silence button. | Alpha, in daily use |
| [315MHzTx-APIWebUI](https://github.com/rotarybean/315MHzTx-APIWebUI) | A web UI and API for sending 315 MHz commands from a Raspberry Pi, with an LLM extension. | Working |

## What I work with

- **Languages:** Python, C++ (refreshing and growing)
- **Hardware:** ESP32, Raspberry Pi, Arduino, Klipper and BigTreeTech boards, SMD-level electronics diagnostics
- **Motion and actuation:** stepper motors, custom kinematics, pneumatic actuation
- **Industrial:** PLC ladder logic (DirectLogic), machine vision
- **Infrastructure:** Linux, Docker, Prometheus, Grafana, self-hosted game servers
- **Design:** Fusion CAD, FDM and resin 3D printing (designs on [Thingiverse](https://www.thingiverse.com/rotarybean/designs))

## My homelab

I run a segmented home network where every node that supports it reports to Prometheus through node_exporter. Items marked *in progress* are still being built.

### Network and monitoring

| System | Role |
|---|---|
| **Cisco Catalyst 2960-X** (24-port PoE) | Main backbone. Isolates the homelab and smart-home VLANs, with a gigabit fiber uplink. The 5 GHz Wi-Fi band is disabled to stay clear of 5.8 GHz analog FPV video. |
| **Raspberry Pi 4 ("wirehole")** | Pi-hole, WireGuard VPN endpoint for my mobile devices, Grafana, Prometheus, an IP camera, and the Sentinel dashboard. |
| **Microsoft Surface Pro 5** | Retired after its touchscreen failed, then revived as a wall-mounted admin display. Runs Linux with Chromium in kiosk mode showing Sentinel. |

**Sentinel** is a dark-theme dashboard I built that shows the camera feed, weather, Pi-hole stats, dual-GPU metrics from ariacore, storage levels, and node status. Using OpenWeatherMap data, custom scripts also recommend which vehicle to drive each day and whether the dogs should be in or out.

### Compute and AI

| System | Role |
|---|---|
| **ariacore** (Ubuntu Server) | Ryzen 5 3600X, 32 GB RAM, RTX 3070, RTX 2070 Super, and RTX 2070. Hosts GGUF LLMs (llama.cpp, Oobabooga, SillyTavern), Stable Diffusion (ComfyUI), and XTTSv2 text-to-speech, plus custom API extensions for home automation. Services run under systemd with GPU use isolated per service and GPU metrics exported to Prometheus. |
| **Cisco UCS C220-M3** | Storage server. A MegaRAID controller manages a fast SSD volume (4x 1 TB) and a media volume (3x 500 GB HDD). Serves Jellyfin and Samba and hosts PostgreSQL, Whisper transcription, LLM analysis, and the REST API for the dispatch pipeline. |
| **Windows Server 2019** | NAS and DLNA server, an analog-to-digital media conversion station (rack VHS and cassette decks), and a local emergency-services radio scanner and recorder. |

### Dispatch monitoring pipeline

[harrisonfd.live](https://harrisonfd.live) (*in progress*) is a public fire dispatch monitor.

```
RTL-SDR → rtl_fm/sox → WAV → rsync → PostgreSQL → Whisper → LLM analysis → REST API → Web UI
```

A Raspberry Pi 3B+ with a PoE hat ("radiopi") captures the radio audio and ships recordings to the storage server. The public site runs behind Nginx with Let's Encrypt SSL, rate limiting, and security headers, with an auto-play queue and per-transmission signal stats. I'm currently tuning the capture chain (gain, PPM correction, filtering) for clean end-to-end transmissions. The pipeline spans the radio Pi, the storage server, an OptiPlex 5060, and ariacore.

### Game servers

| System | Role |
|---|---|
| **Dell OptiPlex 9010 ("arkserver")** | ARK: Survival Ascended dedicated server, run in Docker Compose under a systemd unit. Family PvE with Steam and PS5 cross-play. |
| **Dell OptiPlex 5060** | Bench unit and dispatch-pipeline node, also hosting Sons of the Forest, Rust, and 7 Days to Die dedicated servers. All run as Docker containers with systemd units that keep only one server running at a time. |
| **Older i5 laptop** | Ubuntu with steamcmd, serving as a private game server for family and friends. |

### Controllers and displays

| System | Role |
|---|---|
| **Raspberry Pi 3** | 315 MHz transmitter with web and AI control. See [315MHzTx-APIWebUI](https://github.com/rotarybean/315MHzTx-APIWebUI). |
| **Libre Computer "Le Potato"** (*in progress*) | Climate and lighting controller for the lab and server cabinet, using relay packs (mechanical and solid-state), an IR transmitter and receiver, and three DHT11 temperature and humidity sensors. |
| **B&W broadcast CRT displays** (*in progress*) | Single-board computers driving 4" black-and-white CRTs over composite video. The first build shows game server status through a custom Python monitor ([RackMonitor](https://github.com/rotarybean/RackMonitor)). Next up: a Raspberry Pi 3B+ driving a second tube for dispatch pipeline status. |

### Fabrication

- **[The Doom³](https://github.com/rotarybean/DoomCube):** a climate-controlled, enclosed Klipper and Mainsail printer and laser engraver, built from a da Vinci 1.0 shell with a BigTreeTech Octopus v1.1, a Raspberry Pi 4, a 500 mW laser, RGB lighting, and full air control with shutters and evacuation. Built to print ABS, nylon, and other materials that need a heated build volume.
- **Air-gapped printers:** two custom Marlin builds (200 mm and 300 x 300 x 400 mm) and an Artillery Sidewinder X3 Plus.

### Web projects (in progress)

- [fenton.technology](https://fenton.technology), my portfolio site
- [gamekrypt.com](https://gamekrypt.com), a video game collection tracker

### Client devices

Acer Nitro 17 (primary laptop), iPad Pro 11" (SMB for files, SFTP through Secure ShellFish), and a Samsung Galaxy Book Go (Windows 11 ARM, stripped down to an SSH terminal).

## Get in touch

- Email: [spenser@fenton.technology](mailto:spenser@fenton.technology)
- LinkedIn: [linkedin.com/in/spenserfenton](https://www.linkedin.com/in/spenserfenton)
