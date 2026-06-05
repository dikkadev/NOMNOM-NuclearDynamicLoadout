# NuclearDynamicLoadout

Client-side Nuclear Option mod that turns the aircraft loadout menu into floating hardpoint selectors over the preview aircraft.

## Install

The easiest way to install and update this mod is with **NOMM**, the Nuclear Option Mod Manager:

- NOMM: https://github.com/Combat787/NOMM
- Latest NOMM download: https://github.com/Combat787/NOMM/releases/latest

You can also install manually from this repository's Releases page. Download the latest `NuclearDynamicLoadout-v*.zip` archive and extract it into your Nuclear Option `BepInEx/plugins/` folder. The archive already contains the plugin folder layout.

## About this repository

This GitHub repository is a release mirror for NOMNOM/NOMM automatic updates. The canonical source code and development history live in the Forgejo monorepo:

- Source: https://forge.dikka.dev/lab/nuclear_option_mods

## Metadata

- NOMNOM id: `dev.dikka.nucleardynamicloadout`
- Author: dikkadev
- Tags: QoL, UI
- Release asset format: one `.zip` per release

## Details

`NuclearDynamicLoadout` is a client-side `Nuclear Option` mod that turns the aircraft loadout menu into a floating hardpoint layout over the preview aircraft.

This feature was split out from the older kitchen-sink mod so it can evolve separately from the in-flight HUD and warning tools.

## Current Status

This mod is currently not recommended for release or general installation. It is known to be broken in the current workspace state and needs another fix pass before it should be published through NOMNOM/NOMM.

## Features

- floating dropdowns positioned over the aircraft hardpoints
- connector lines from each dropdown to its hardpoint group
- simple collision-avoidance layout so selectors spread out instead of stacking
- keeps the stock loadout logic and weapon availability rules behind the scenes
- separate config toggle in case you want the plugin installed but temporarily disabled

## Requirements

- `Nuclear Option`
- `BepInEx 5`

## Installation

1. Install BepInEx for `Nuclear Option`.
2. Build the mod or download a release archive.
3. Extract the `NuclearDynamicLoadout` folder into `BepInEx/plugins/`.

Expected layout:

```text
BepInEx/
  plugins/
    NuclearDynamicLoadout/
      NuclearDynamicLoadout.dll
```

## Configuration

Main config file:

- `BepInEx/config/dev.dikka.nucleardynamicloadout.cfg`

Key setting:

- `Enable Dynamic Loadout`

