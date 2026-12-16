# 云海西行 · Cloud Sea Westward

A Journey to the West-inspired hero-collector / battler game by Eric.
35 heroes across seven realms （仙界 / 人界 / 妖界 / 佛界 / 冥界 / 圣界 / 魔界）, 81 trials on the road west.

> Logo: golden 云海西行 calligraphy with the Monkey King's staff and clouds
> (logo and app icon are kept with the game project; a copy will be added here later).

## Download / 下载

Download link coming soon — the Windows build will be published under
[Releases](https://github.com/xinyufan0824-collab/yunhai-xixing/releases).

## How updates work / 更新方式

This repository is the game's official update home. Only the owner can change it;
players only receive updates.

- **Hero skills & stats （技能/数值）** — `heroes-config.json` in this repo.
  The game checks this file on every launch. When Eric publishes a new version
  (version number increased), every player's game applies the new hero
  skills/stats automatically on next launch. No reinstall needed.
- **Whole-game updates （新模式/修复）** — published as GitHub Releases.
  Installed copies of the game download the new version automatically and
  prompt the player to restart.
- **Two builds** — a DEV/GM build for Eric only (GM管理， 无限充值， hero editor),
  and a player build without GM mode. Players cannot edit heroes; updates only
  ever come from this repository.

## Files

- `heroes-config.json` — live hero skill/stat configuration (versioned)
- `version.json` — current config/app version info
