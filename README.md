# Mix Gain Assistant

A standalone LUNA Add On for technical gain staging and initial mix balance. Works independently or as the next step after [Mix Project Organizer](https://github.com/LowLandsWave/Mix-Project-Organizer).

## Download and install

Get the latest **.lunaaddon** from [Releases](https://github.com/LowLandsWave/Mix-Gain-Assistant/releases/latest) and open it with LUNA. Alternatively, in LUNA Settings > Add Ons > Import, paste this repository URL:

https://github.com/LowLandsWave/Mix-Gain-Assistant

Requires Universal Audio LUNA 3.1.4 or newer on macOS. No external helper or additional plug-in is required. Open a session and select **Add Ons > Mix Gain Assistant**. The Add On opens in its own resizable window.

## Features

- **Mix Gain Staging:** measure a selected mix bus and prepare a common gain adjustment to a configurable true-peak target (default −6 dBTP).
- **Auto Balance (LUFS):** establish a technical starting balance between instrument categories, using adjustable relative loudness offsets and retaining relative levels inside groups.
- **Track Normalization:** normalize selected audio tracks to a true-peak or integrated LUFS target.
- **Peak strategy:** use a hard peak target or ignore a limited number of isolated peaks. The peak-repair report flags exceeding regions for manual attention.
- Four interface languages and a fixed setup area with a scrollable track list.
- Optional handoff from Mix Project Organizer 4.1.0, including automatic read-only analysis. Gain changes require explicit action.

## Important

Use analysis as a technical starting point, not a finished artistic mix. In the isolated-peak mode, actual peaks can exceed the representative target; inspect and repair them manually. True peak is estimated, not a certified meter. Save your session before applying changes. Read the English and Dutch documentation included in the package for details.

## Compatibility and privacy

Tested in LUNA on macOS, including the Organizer handoff and independent reopening. Not yet verified on a second Mac. No personal audio, templates, credentials, settings or fixed user paths are bundled. The LUNA Builder SDK license and notices are included in the Add On.

Independent community project; not an official Universal Audio product.
