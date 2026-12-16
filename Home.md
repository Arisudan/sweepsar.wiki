<div align="center">

<img src="https://raw.githubusercontent.com/Arisudan/sweepsar/main/assets/logo.png" alt="SweepSAR logo" width="110">

# SweepSAR

**Plan search-and-rescue drone surveys in seconds. Offline. No dependencies.**

Give it an area. Get a lawn-mower flight path, a battery-aware sortie plan and files for your ground station.

[![CI](https://github.com/Arisudan/sweepsar/actions/workflows/ci.yml/badge.svg)](https://github.com/Arisudan/sweepsar/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Arisudan/sweepsar)](https://github.com/Arisudan/sweepsar/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](https://github.com/Arisudan/sweepsar/blob/main/LICENSE)
[![Runtime dependencies](https://img.shields.io/badge/runtime%20dependencies-0-brightgreen)](https://github.com/Arisudan/sweepsar/blob/main/pyproject.toml)

**[Get started](Getting-Started)** · **[Desktop app](Desktop-App)** · **[Command line](Command-Line)** · **[Roadmap](Roadmap)** · **[Contribute](Contributing)**

<img src="https://raw.githubusercontent.com/Arisudan/sweepsar/main/docs/assets/preview.png" alt="A concave search area covered by colour-coded battery sorties" width="760">

</div>

> [!WARNING]
> **Planning only.** SweepSAR never connects to, arms or controls a vehicle. Every plan is a proposal: review it, follow local drone regulations and fly only with qualified operators. Start with the [Field checklist](Field-Checklist).

## What it does

| Plan | Fit | Export |
| --- | --- | --- |
| Lawn-mower coverage of any GeoJSON or KML polygon, at any heading, including concave areas | Path length, a lower-bound flight time and a battery check, split into sorties that each return to launch | GeoJSON, a minimal QGroundControl `.plan`, and an offline SVG preview |

## Choose your path

| I want to... | Go to |
| --- | --- |
| Install it and plan my first survey in two minutes | [Getting started](Getting-Started) |
| Use the Linux desktop app | [Desktop app](Desktop-App) |
| Script it or run it on a server | [Command line](Command-Line) |
| Pick altitude, overlap and heading sensibly | [Choosing parameters](Choosing-Parameters) |
| Understand the files and the picture it produces | [Understanding the output](Understanding-the-Output) |
| Know what to check before a real flight | [Field checklist](Field-Checklist) |
| See the maths behind the numbers | [How it works](How-It-Works) |
| Fix an error message | [Troubleshooting](Troubleshooting) |
| Help build it | [Contributing](Contributing) |

## Status

SweepSAR is **early-stage software** (see the [Roadmap](Roadmap)). The planner is tested and the desktop app runs on Linux. Terrain, wind and obstacles are not modelled, so treat every number as an estimate.

---

*MIT licensed · [Source code](https://github.com/Arisudan/sweepsar) · [Releases](https://github.com/Arisudan/sweepsar/releases) · [Issues](https://github.com/Arisudan/sweepsar/issues) · [Discussions](https://github.com/Arisudan/sweepsar/discussions)*
