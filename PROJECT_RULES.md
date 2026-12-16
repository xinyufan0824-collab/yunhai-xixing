# 云海西行 · 项目开发规则 (PROJECT_RULES)

> 制定：2026-12-16，Eric 提出并确认。后续所有会话先读本文件，无需重新解释。
> Read this first in every session. Goal: modular, permanent-ID, versioned development — less token waste, fewer update bugs.

## 十条规则 (Eric's 10 rules)

从现在开始，《云海西行》采用模块化、永久ID和版本化开发管理，以减少Token消耗并避免更新导致其他功能出现BUG。

1. 为所有游戏系统建立固定代号，并记录在 PROJECT_RULES.md 中。
2. 为所有神将建立唯一且永久不变的ID，神将名称、图片、技能、属性和存档均通过ID关联。
3. 将神将数据、技能数据、战斗逻辑、养成系统、招募系统、GM系统、存档系统和UI独立管理。
4. 每次更新前确认当前版本，仅阅读和修改本次更新涉及的文件及必要依赖，禁止无必要地重新生成整个游戏。
5. 未经我的明确要求，不得修改其他系统、神将数值、图片、界面风格和已存在的功能。
   - **例外条款（2026-12-16 补充）**：若某次修改技术上必须触及其他系统，必须先向 Eric 说明原因并获得同意，再动手。不得先斩后奏。
6. GM修改的神将全局数据应与单个玩家存档分离，并持久化保存，使所有新旧存档均能读取最新神将配置。
7. 每次更新前建立可回滚备份，旧存档必须尽可能兼容新版本。
8. 每次更新后检查相关功能及受影响的依赖系统，记录版本号、修改文件、更新内容及已知问题。
9. 将长期开发规则、系统代号、神将ID、技能系数和版本记录保存在项目文件中，方便后续会话直接读取，无需重新解释。
10. 除非我主动要求，不需要每次输出完整源代码和重复解释已有系统，只需要提供更新结果及简短修改记录。

总原则：在现有游戏基础上逐步建立这些机制，不重新制作游戏，不改变现有玩法和美术风格。
(Phase the work in gradually. Never remake the game; never change gameplay or art style unasked.)

## 系统代号 (System codenames)

| 代号 | 系统 | 范围 / 边界 |
|---|---|---|
| SYS-DATA | 神将数据 | 68 位神将基础数据（56 现行 + 12 退役）（ID/名称/阵营/稀有度/基础属性）；见 HERO_IDS.md |
| SYS-SKILL | 技能数据 | 技能名称、系数、目标、效果规则（GM 可调部分） |
| SYS-BATTLE | 战斗逻辑 | 回合、伤害计算、怒气、胜负、演武 |
| SYS-GROW | 养成系统 | 升级、升星、装备/养成资源消耗 |
| SYS-RECRUIT | 招募系统 | 卡池、概率、保底、仙市 |
| SYS-GM | GM 系统 | GM管理、神将编辑、配置导出/导入（仅 DEV 版） |
| SYS-SAVE | 存档系统 | 本地存档、导入/导出、版本迁移 |
| SYS-UI | 界面 | 页面、菜单、样式、美术资源引用 |
| SYS-UPDATE | 更新系统 | 远程神将配置拉取、整包自动更新、版本检查 |
| SYS-BUILD | 构建发布 | Electron 打包、DEV/玩家双版本、安装包、GitHub 发布 |

模块边界：一个系统只通过明确接口影响其他系统；跨系统修改必须在 VERSION_LOG.md 记录并遵守规则 5 例外条款。
(Current state: game is still largely one HTML file; split module by module in later phases, testing after each. Phase 1 = docs only.)

## 永久 ID 政策 (Permanent ID policy)

- 神将 ID 一经分配永久不变：**禁止重排、禁止复用**已删除神将的 ID。
- 新增神将只能在末尾追加新 ID（下一个可用 ID：68）。
- 名称、图片、技能、属性、存档、GM 配置全部以 ID 为主键关联；改名不改 ID。
- 完整 ID 表见 HERO_IDS.md。

## 版本规则 (Version scheme)

- 游戏版本：`主.次.修订`。例：1.0.0 首个玩家版；1.1.0 新内容/新模式；1.1.1 Bug 修复/小平衡；2.0.0 重大改版。
- 神将配置版本：独立递增整数 v1、v2、v3…（heroes-config.json 的 version 字段）。回滚 = 用更高版本号重新发布旧数值。
- GitHub Release 标签：v1.0.0、v1.1.0…，旧版本保留可下载，用于回滚。

## 更新流程 (Update workflow)

1. 确认当前版本（游戏版本 + 配置版本，查 VERSION_LOG.md）。
2. 只读本次涉及系统的文件及必要依赖（规则 4）。
3. 修改前建备份（Git 提交/标签或文件副本），确保可回滚（规则 7）。
4. 实施修改；不触及其他系统（规则 5，例外须先说明并获同意）。
5. 测试受影响功能及依赖系统（规则 8）。
6. 更新 VERSION_LOG.md：版本号、日期、修改文件、更新内容、已知问题。
7. 发布：神将数值 → 更新 heroes-config.json 并递增配置版本；整包 → 新版本号构建并发布 Release。玩家版自动更新，DEV/GM 版不自动覆盖 Eric 的本地编辑。

## 存档兼容 (Save compatibility)

- 旧存档必须尽可能兼容新版本；存档结构变更必须写迁移逻辑并保留备份键。
- GM 全局神将配置与玩家存档分离（规则 6）：配置更新对所有新旧存档生效，不覆盖玩家进度。
- DEV 版与玩家版使用独立存储（不同 appId/userData），互不污染。

## 双版本 (Two builds)

- **DEV/GM 版**（Eric 专用，永不发布）：含 GM管理、无限充值、神将编辑；不拉取远程配置覆盖本地编辑。
- **玩家版**（对外发布）：无 GM 入口、无无限充值；自动拉取已发布的神将配置与整包更新。
- 只有 Eric 能发布更新（GitHub 账号 xinyufan0824-collab / 仓库 yunhai-xixing，公开仓库只读对外）。
