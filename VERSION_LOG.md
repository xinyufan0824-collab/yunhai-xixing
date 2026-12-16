# 云海西行 · 版本记录 (VERSION_LOG)

> 每次更新后在此记录：版本号、日期、修改文件、更新内容、已知问题（规则 8）。

## 游戏 1.1.0 — 2026-12-16（SYS-RECRUIT 招募更新）
- 概率：红将 1%、橙将 10%、紫将 30%、蓝将 59%（原红 7%/橙 25%/紫 38%/蓝 30%）。
- 红将保底：自上次红将起第 71 抽起红概率每抽 +2%（71 抽 3%、80 抽 21%、90 抽 41%、99 抽 59%），第 100 抽必出红将；抽到红将重新计数。公式：count≤70 时 1%，71–99 时 1%+(count-70)×2%，≥100 时 100%。
- 十连必出橙将或红将（前 9 抽无橙/红时第 10 抽保底，红保底优先）。去掉百连，仅保留单抽+十连。
- 招募动画：十连中每一位橙将/红将都依次放大揭晓（原仅第一位橙将放大）；无橙/红时仍揭晓最佳一位。紫/蓝神将本身未改（Eric 后续重设）。
- 招募界面显示距红将保底抽数；招募规则弹窗同步新概率。存档 pity 上限 30→100，旧存档（pity≤29）兼容。
- 修改文件：game/index.html（draws/招募界面/规则弹窗/StarLake.cast+hold）、package.json（1.1.0）、scripts/installer-player.nsi、scripts/installer-dev.nsi（1.1.0，exe 以 ASCII 名暂存 + /oname 还原中文名，绕开 makensis 中文路径崩溃）。
- 构建：DEV/GM + 玩家双版本 zip 与安装包 1.1.0；1.0.0 文件保留回滚。备份：backups/game-index-1.0.0-before-recruit-1.1.0.html。
- 验证：双版本脚本 node --check 全过；玩家版 GM管理/无限充值/百连均为 0；模拟抽卡早期红 0.99%/橙 9.90%/紫 30.02%/蓝 59.09%，100 抽必红，十连保底 50000 次模拟 0 失败，平均约 54 抽出红。

## 游戏 1.0.0 — 2026-12-16
- 首个独立 PC 版：Electron 打包（1280×720，F11 全屏），脱离 ChatGPT 托管。
- 双版本：DEV/GM 版（Eric 专用，含 GM管理/无限充值/神将编辑，不自动更新覆盖本地编辑）+ 玩家版（移除 GM/无限充值入口与命令，远程配置自动更新开启）。
- Windows 安装包（NSIS，桌面快捷方式）：Yunhai-Xixing-Setup-1.0.0.exe / Yunhai-Xixing-DEV-GM-Setup-1.0.0.exe；另有 zip 便携版。
- GitHub 更新通道：xinyufan0824-collab/yunhai-xixing，heroes-config.json 远程神将配置拉取（SYS-UPDATE），整包更新走 GitHub Releases。
- 新 Logo（金色云海西行书法 + 金箍棒 + 祥云）及方形图标。
- 修改文件：app-project/（main.js、preload.js、update-layer.js、scripts/build-variants.js、electron-builder.*.json、game/index.html 注入更新层与双版本守卫）。

## 神将配置 v1 — 2026-12-16
- heroes-config.json 模板上线（version=1，heroes 为空，玩家版安全忽略）。
- 下一步：Eric 在 GM 版导出配置后，以 v2 发布真实数值。

## 文档 Phase 1 — 2026-12-16
- 新增 PROJECT_RULES.md（十条规则+系统代号）、HERO_IDS.md（35 位神将永久 ID）、VERSION_LOG.md。本阶段无游戏代码改动。

## 已知问题 (Known issues)
- 安装包未签名：Windows SmartScreen 提示「Windows 已保护你的电脑」，需点「更多信息 → 仍要运行」。
- Linux 构建的 .exe 图标仍为默认 Electron 图标（Logo 已入项目，Windows/Wine 构建时嵌入）。
- 玩家版经济未再平衡：移除无限充值后，元宝产出/价格需平衡一轮再发布。
- 玩家版内 GM 代码仍存在但不可达（无入口、命令守卫、文案清除）；彻底删除留待模块化阶段。
- 整包自动更新依赖 electron-builder 的 Release 产物；自定义 NSIS 安装包不生成 latest.yml，后续整包更新需 Windows/Wine 构建或手动换安装包。神将配置更新不受影响。
- 玩家存档为本机存储，无云存档同步。
