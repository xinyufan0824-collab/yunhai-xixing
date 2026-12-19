# 云海西行 · Cloud Sea Westward

A Journey to the West-inspired hero-collector / battler game.
56 heroes across seven realms （仙界 / 人界 / 妖界 / 佛界 / 冥界 / 圣界 / 魔界）, 81 trials on the road west.

> Logo: golden 云海西行 calligraphy with the Monkey King's staff and clouds
> (logo and app icon are kept with the game project; a copy will be added here later).

## Download / 下载

Download link coming soon — the Windows build will be published under
[Releases](https://github.com/xinyufan0824-collab/yunhai-xixing/releases).

## How updates work / 更新方式

This repository is the game's official update home. Only the owner can change it;
players only receive updates.

- **Hero skills & stats （技能/数值）** — `heroes-config.json` in this repo.
  The game checks this file on every launch. When a new version is published a new version
  (version number increased), every player's game applies the new hero
  skills/stats automatically on next launch. No reinstall needed.
- **Whole-game updates （新模式/修复）** — published as GitHub Releases.
  Installed copies of the game download the new version automatically and
  prompt the player to restart.
- **Two builds** — a DEV/GM build for the developer only (GM管理， 无限充值， hero editor),
  and a player build without GM mode. Players cannot edit heroes; updates only
  ever come from this repository.

## Versions & rollback / 版本与回退

Every release gets a version name, so we can always go back.

**Game versions** (the downloadable game itself):

- `1.0.0` — first release
- `1.1.0`, `1.2.0` … — new content (new mode, new heroes, big changes)
- `1.1.1`, `1.1.2` … — small bug fixes only

Each game version is published as a GitHub Release tagged `v1.0.0`, `v1.1.0`, etc.
Old releases stay downloadable forever, so if a new version has a problem,
players can re-download the previous version (rollback), and the developer can re-publish
the older build as the current one.

**Hero-config versions** (skills/stats only) are separate simple numbers:
`version: 1`, `2`, `3` … in `heroes-config.json`. Every balance change bumps
this number by 1. Players' games only apply a config with a higher number
than the one they already have. To roll back a bad balance change, publish the
old hero values again with a new, higher version number.

**File history** — GitHub keeps every old version of every file in this repo.
Any previous `heroes-config.json`, `version.json`, or README can be viewed and
restored from the commit history at any time. Nothing is ever lost.

## Files

- `heroes-config.json` — live hero skill/stat configuration (versioned)
- `version.json` — current config/app version info
