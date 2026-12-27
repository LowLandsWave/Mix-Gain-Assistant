<p align="center">
  <img src="icon.png" alt="Mix Gain Assistant icon" width="128">
</p>

<h1 align="center">Mix Gain Assistant</h1>
<p align="center">Establish a measured, technically balanced starting point for your mix.</p>
<p align="center"><b>LowLandsWave · LUNA Add Ons</b> · Utility</p>
<p align="center"><a href="https://github.com/LowLandsWave/Mix-Gain-Assistant/releases/latest"><b>Download latest release</b></a> · <a href="https://github.com/LowLandsWave/Mix-Gain-Assistant/issues">Report an issue</a></p>

---

Mix Gain Assistant provides measured mix-bus gain staging, technical LUFS group balance, true-peak and integrated LUFS track normalization, and isolated-peak reporting.

## Features

- Gain-stage a selected mix bus toward a configurable true-peak target; preserve existing balance or use technical group balancing.
- Normalize selected tracks to true peak or integrated LUFS.
- Use LUFS category balance with a common mix target and verification renders.
- Choose Fast Estimate, Quick or Detailed analysis, with a separate peak-region report.
- Apply gain through Utility Trim (default) or Clip Gain without changing mixer faders or audio files.
- Optionally ignore a small number of isolated peaks and report their locations for manual repair.

## Installation

1. Download the .lunaaddon file from the [latest release](https://github.com/LowLandsWave/Mix-Gain-Assistant/releases/latest).
2. Open it with Universal Audio LUNA and confirm installation or replacement.
3. Start the add-on as described below.

**Requirements:** LUNA 3.1.4 or newer. Tested on macOS only. No external helper or server is required. Updating an add-on can reset locally saved add-on preferences.

## Workflow

1. Open a LUNA project and choose Add Ons > Windows > Mix Gain Assistant.
2. Select the measurement bus, desired method, targets, gain location and tracks, then analyze.
3. Review proposed changes and apply/verify only when ready.

**Note:** True peak is estimated; isolated-peak mode is not a hard peak ceiling. Fast Estimate approximates group loudness from source audio and does not model all mix processing. Use Quick or Detailed for rendered group measurements. Nonlinear mix processing can prevent convergence. Always check the final rendered measurement.

## Current release · 2.8.0

Fast Estimate reduces a typical combined LUFS group and mix correction from six to two full render jobs, while retaining actual mix-bus verification. The number of renders and runtime depend on the session. Utility Trim and Clip Gain are selectable in both workflows. Seven automated test suites passed; installation and project discovery were verified in LUNA on macOS. Live gain application and wall-clock speed improvement still require testing.

All audio and project processing occurs locally. Review changes and keep a project backup before applying processing. This independent add-on is not affiliated with or endorsed by Universal Audio.

## The LowLandsWave LUNA collection

[Mix Project Organizer](https://github.com/LowLandsWave/Mix-Project-Organizer) · [Send Mixer](https://github.com/LowLandsWave/Send-Mixer)

---
