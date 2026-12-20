# 云海西行 · 版本记录 (VERSION_LOG)

> 每次更新后在此记录：版本号、日期、修改文件、更新内容、已知问题（规则 8）。

## 游戏 1.5.2 — 2026-12-19（SYS-UI/SYS-SAVE/SYS-BATTLE 开服七日签到+红将自选+精修模型+HD加载视频+红将战斗动作样板，测试版未发布）
- 开服七日签到（开发者要求）：主页入口「七日签到」（可领时红点），按真实日历天解锁、按顺序领取、可补领；旧存档更新后首次登录当天=开服第1天；每天首次进入有可领奖励时弹窗。奖励配置在 game/index.html 的 SIGNIN_REWARDS 数组（改奖励只改这个数组）：第1天橙将自选×1、第2天招募卷轴×10、第3天元宝500、第4天修为丹20、第5天铜钱20000、第6天招募卷轴×5、第7天红将自选×1。
- 红将自选道具：红水晶图标内嵌 art/redpick.webp；背包道具格点使用→7位红将列表挑选（重复转该神将碎片+100，新结识自动上阵空位，消耗1个）；GM管理底部加「红将自选+1」「签到推进一天」「签到重置」方便测试。背包碎片格子名称下不再显示稀有度文字（只显示界别+升星进度，稀有度仍由图标边框颜色区分）。
- 全56位神将精修模型：410×512透明webp（原360×450等比放大、脚底基线对齐，去光晕/锐化/调色）替换内嵌 art/model{id}.webp；加载时归一化绘入原360×450纹理空间，骨骼地标/身高/战斗网格不变，宽高比差<0.1%无变形；布阵/演武同步。源图与前后对照在 battle-models/polished-v2/（contact-before-after.jpg）。
- HD加载视频：天帝/嬴政加载视频换1920×1080/24fps/16秒正放+倒放无缝循环版（各约8.5MB，CRF24），poster同步换HD帧；加载窗口保持1280×720（视频缩放显示更清晰，不放大窗口避免小屏溢出），随机二选一/开始游戏按钮/加载音乐不变。
- 红将战斗动作增强（样板，开发者优先看）：仅7位红将，其他神将不变，战斗时长/回合流程/数值不变。待机呼吸浮动+脚下专属色呼吸光环；攻击向目标突进（远程红将也突进一段再退回）+武器挥击弧光/拖尾+专属粒子：天帝雷电（折线闪电）、嬴政剑气（金色剑痕）、牛魔王火焰冲撞（压低冲锋+火焰爆发）、观音莲花光（花瓣绽放）、阎王幽魂（魂影绕目标升起）、孙悟空金箍棒残影（多重金色弧影+翻棍）、白骨精紫雾（紫雾弥漫）；红将受击后仰/闪光更明显，死亡上浮+专属色粒子消散。预览（真实战斗无头截帧）：battle-actions-preview/（red-heroes-battle-actions.gif/.mp4、contact-red-heroes.jpg、frames/）。
- 全员初始特色数值重置（开发者要求，覆盖1.4.2每人特色默认值）：56位神将默认闪避0、命中0、反伤0、吸血0、暴击率15%、暴击伤害80%，全部GM可改（已保存的GM修改/导入配置仍会覆盖默认值，如需全清用GM「全部恢复默认」）。
- GM绝技新增免伤/增伤（开发者要求）：治疗与召唤页在护盾/治疗下方各加一组三字段（比例/目标/基数，与护盾/治疗同款）。绝技施放时给目标加增益：增益% = 基数（自身攻击力或目标生命上限）×比例% 的数值（例：攻击500×4% = 20%），免伤上限80%、增伤上限200%，持续整场、重复施放取较高值不叠加，比例0=关闭、默认全0不改平衡。免伤增益与被动「自身免伤」（mitigation，神将属性页额外效果）分开、乘算叠加，不冲突；增伤对普攻/绝技/追击都生效。战斗内有飘字（免伤+20%/增伤+20%）、神将名牌标记（免/增%）与战况面板状态。导出配置含新字段，旧配置（无新字段）可正常导入。
- 神将基础数值新增伤害加成/伤害减免（开发者要求）：默认均为0，GM管理→神将属性→特色数值可逐人改，神将详情「更多属性」显示。战斗：造成伤害×(1+(伤害加成+增伤增益)%)，一个乘区相加；受到伤害×(1-减免%)，减免=被动自身免伤/天赋+伤害减免+免伤增益相加、总上限90%。导出配置含新字段，旧配置可导入。
- 修改文件：game/index.html（SIGNIN_REWARDS/签到/红将自选/背包碎片名、精修model内嵌、Figures模型归一化、BattleScene RED_FX红将动作、全员特色数值默认值重置、Rules/GM/战斗免伤增伤三字段增益+伤害加成/伤害减免、版本角标1.5.2）、assets/loading-video.mp4+loading-video2.mp4+loading-poster.jpg+loading-poster2.jpg（HD版）、splash.html/main.js（HD注释，窗口不变）、package.json/update-config.json/update-layer.js（1.5.2）、scripts/installer-player.nsi/installer-dev.nsi/installer.nsi（1.5.2；安装包改非solid LZMA压缩，因新体积下makensis solid块mmap会bus error，安装体验不变、包略大）、VERSION_LOG.md。备份：backups/before-signin-1.5.2/、backups/before-integration-1.5.2/、backups/before-stats-buffs-1.5.2/、backups/before-dmgstats-1.5.2/。
- 构建：玩家版+DEV/GM版1.5.2安装包、latest.yml、blockmap（dist/）；安装包图标只用NSIS编译期Icon/UninstallIcon，未对安装包做resedit后处理。未发布GitHub Release（1.5.1亦未发布），开发者先测试；发布仍须上传exe+latest.yml+blockmap三个文件。
- 验证：双版本17/17脚本node --check全过（+main/preload/splash-preload/update-layer）；玩家版GM管理/无限充值均为0；双版本asar内含56张精修model贴图（与源图哈希一致）+两支HD加载视频（1920×1080/24fps/16秒）+红将自选图标；真实战斗无头截帧验证7位红将绝技特效/待机/死亡消散（battle-actions-preview/）；特色数值重置（56人15/80/0/0/0/0）、免伤/增伤导出导入与旧配置兼容、战斗数学（攻击500×4%=免伤/增伤20%、免伤后1000伤害→800、增伤命中559 vs 无增伤459、上限80%/200%；伤害加成30+增伤20命中709、伤害减免25+免伤20受1000→550、减免总上限90%受1000→100、被动免伤22+减免8受1000→700）无头逻辑测试全过。未在Windows实机运行。

## 游戏 1.5.1 — 2026-12-19（SYS-UI/SYS-GROW/SYS-SAVE 背包重设计+碎片图标+橙将自选新手礼包+天帝/嬴政视频加载页，测试版未发布）
- 神将碎片图标（开发者批准样品）：全56位现行神将各一张菱形水晶碎片图标（局内海报脸部裁切+稀有度色边框发光+金色内线+小碎片角标，256×256透明webp约26KB/张），内嵌 art/frag{id}.webp；源图/对照图在 fragment-icons/（contact-all56.jpg）。
- 背包重设计：货币（元宝/铜钱/招募卷轴/修为丹）放顶部固定栏，不进格子；神将碎片改格子网格（碎片图标+名称+稀有度/界/升星进度+持有/下次所需+进度条+可升星角标，点格子跳神将详情，按稀有度→界排序，只显示已有碎片或已拥有神将，逻辑不变）；道具格子区+空状态+未来道具预留；详情页与养成页升星处加碎片小图标。
- 橙将自选道具（开发者要求）：亮版金翼橙晶图标抠图透明内嵌 art/orangepick.webp；新存档（首次进入/重开）弹窗新手礼包「点击领取」得橙将自选×1进背包；背包道具格点使用→14位橙将列表挑选（重复转碎片+80，新结识自动上阵空位，消耗1个）；GM管理底部加「橙将自选+1」。
- 新手不再送初始神将：新存档阵容为空（原孙悟空/猪八戒/唐僧/仙子/侍卫移除），靠橙将自选+招募组队；空队布阵/战斗有引导提示不崩溃，空阵位不再自动塞孙悟空；老存档不受影响（礼包仅新档，存档导入兼容 orangePick/giftPending 与空阵容）。
- 加载页改版（开发者提供视频）：天帝/嬴政两支横屏视频每次启动随机二选一（各50%），全屏16秒正放+倒放无缝循环（1280×720/24fps/CRF26约3.3MB/支，poster兜底帧），金色云海西行标题+加载条，游戏就绪后「加载中」变「开始游戏」金色按钮（hover/按下效果），点击淡出进游戏；加载音乐《英雄归还》照常播放、点击后淡出；无边框窗改1280×720，20秒兜底启用按钮，加载失败按钮禁用并报错。新增 splash-preload.js（开始信号IPC）。
- 修改文件：game/index.html（frag/orangepick内嵌、backpack重写、welcomeGift/orangePickMenu、starter/giftPending/orangePick、空队引导、GM橙将自选+1、版本角标1.5.1）、splash.html（重写）、splash-preload.js（新）、main.js（1280×720、ready启用按钮、IPC开始）、assets/loading-video.mp4+loading-video2.mp4+loading-poster.jpg+loading-poster2.jpg（新）、scripts/build-variants.js、electron-builder.player/dev.json（splash-preload打包）、package.json、update-config.json、update-layer.js、scripts/installer-player.nsi、scripts/installer-dev.nsi（1.5.1）、VERSION_LOG.md。备份：backups/before-backpack-1.5.1/。
- 构建：玩家版+DEV/GM版1.5.1安装包、latest.yml、blockmap（dist/）；安装包图标只用NSIS编译期Icon，resedit只嵌stage游戏exe。未发布GitHub Release，开发者先测试；发布仍须上传exe+latest.yml+blockmap三个文件。
- 验证：双版本17/17脚本node --check全过（+main/preload/splash-preload/update-layer）；玩家版GM管理/无限充值均为0；双版本asar内含56张frag贴图+orangepick+两支加载视频；新存档流程逻辑检查全过（无初始神将/礼包领取/橙将挑选消耗/重复转碎片/空队引导/GM发放）；加载页Electron无头截图验证（天帝/嬴政两版、按钮加载中→开始游戏）。未在Windows实机运行。

## 游戏 1.5.0 — 2026-12-19（SYS-GROW/SYS-DATA/SYS-SAVE/SYS-UI 加法池+碎片升星+背包+全56位神将新局内模型，测试版未发布）
- 红将动态海报补齐（开发者自制提供）：牛魔王 anim10（替换放大缩小旧版）、观音 anim15（替换震动旧版）、阎王 anim20（新增）、孙悟空 anim25（重做替换）、白骨精 anim30（新增），原1200×1312/6秒/50fps，居中裁切720×960、正放+倒放12秒无缝循环、24fps、CRF23（2.0–2.8MB）。至此7位红将动态海报全齐（天帝/嬴政保留原版）。旧 anim10/15/25 备份 backups/before-anim-eric-1.5.0/。双版本安装包重打，latest.yml/blockmap 重新生成；安装包图标只用 NSIS 编译期 Icon，未对安装包做 resedit。验证：双版本17/17脚本 node --check 全过；玩家版 GM管理/无限充值均为0；双版本 asar 内含7支 anim。未发布，未在 Windows 实机运行。
- 加载页音乐更换 + 孙悟空动态海报（开发者选定/提供）：加载页音乐由《山魔王的宫殿》换为 Otomusu《英雄の帰還》（免费商用免署名），取0:15起凯旋英雄段做33秒无缝循环（3秒交叉淡化），-16.00 LUFS、128kbps，替换 assets/loading.mp3，splash 自动播放/淡入淡出不变。孙悟空动态海报为开发者自制版（原1200×1312/6秒/50fps），居中裁切720×960、正放+倒放12秒无缝循环、24fps、CRF23约2.2MB，替换 assets/anim25.mp4（构图比旧版宽，不再太大屏）；旧 loading.mp3 与旧 anim25 备份 backups/before-loadingmusic-1.5.0/。双版本安装包重打，latest.yml/blockmap 重新生成；安装包图标只用 NSIS 编译期 Icon，未对安装包做 resedit。验证：双版本17/17脚本 node --check 全过；玩家版 GM管理/无限充值均为0。未发布，未在 Windows 实机运行。
- 紫/蓝将新局内模型 + 红/橙裁剪修复（开发者 要求紫蓝也做、衣服裁剪漏边要改，如天帝/蜘蛛精）：紫将21位（雷公3、电母35–罗刹女54）+蓝将14位（灵石猴29、仙子55–血魔67）按海报全身模型集成，至此全56位现行神将均为海报同款全身模型（art/model{id}.webp 共56张，布阵/演武 bodyArt 同步，战斗动画逻辑不变，加载失败回退旧图集）。生成时要求人物完整入框留白边；复查红/橙21张源图贴边情况，重生11位贴边者：天帝0、牛魔王10、阎王20、孙悟空25、白骨精30、太白金星2、狄仁杰7、铁扇公主11、文殊17、黑无常22、蜘蛛精32（新图衣服/头发/武器完整入框，抠图画布四周留 padding、脚底基线对齐）；紫蓝首批贴边的蒙恬38/黑熊精40/阿修罗女52亦重生。源图/脚本/检查图在 battle-models/purple-v1、blue-v1、regen-v1（contact-all.jpg 海报|模型对照、cutout-check.jpg 深底检查、cutout-check-all56.jpg 全56深底总览）。备份：backups/before-purpleblue-models-1.5.0/。双版本安装包重打，latest.yml/blockmap 重新生成；安装包图标只用 NSIS 编译期 Icon，未对安装包做 resedit。验证：双版本17/17脚本 node --check 全过；玩家版 GM管理/无限充值均为0；双版本 asar 内含56张 model 贴图；两安装包末尾 CRC 与 makensis 输出一致。未在 Windows 实机运行。
- 橙将新局内模型（开发者 要求顺便一起做，按海报样子制作）：王母（1）、太白金星（2）、白起（6）、狄仁杰（7）、铁扇公主（11）、玉面狐狸（12）、普贤（16）、文殊（17）、白无常（21）、黑无常（22）、猪八戒（26）、唐僧（27）、蝎子精（31）、蜘蛛精（32）全身站姿模型替换旧 spirits 图集贴图，与红将同一集成方式。生成前逐一核对模型与海报映射（contact-all.jpg 海报|模型对照，14 位全部吻合、无需纠正；普贤模型无白象、文殊无青狮，为单人站姿）。白底边缘连通抠图（王母/太白金星/白无常白袍保留完整），统一 360×450 透明贴图、脚底基线对齐、身高 396–404，单张 webp 34–69KB，内嵌为 art/model{id}.webp（红+橙共 21 张）。战斗 Figures 动画逻辑不变，仅贴图与估算骨骼地标/身高替换，加载失败回退旧图集；布阵/演武 bodyArt 同步新模型。源图/抠图脚本/检查图在 ~/workspace/yunhai-game/battle-models/orange-v1/（make_cutouts.py、contact-all.jpg、cutout-check.jpg 深底检查）。备份：backups/before-orangemodels-1.5.0/。双版本安装包重打，latest.yml/blockmap 重新生成；安装包图标只用 NSIS 编译期 Icon，未对安装包做 resedit 后处理。验证见本条末尾红将验证同法（脚本 node --check、玩家版无 GM 文案、双版本 asar 内含 21 张 model 贴图、安装包 CRC 与 makensis 一致）。未在 Windows 实机运行。
- 红将新局内模型（开发者 批准，按海报样子制作）：天帝（0）、嬴政（5）、牛魔王（10）、观音（15）、阎王（20）、孙悟空（25）、白骨精（30）全身站姿模型替换旧 spirits 图集贴图。白底用边缘连通抠图（只删与边框连通的浅色背景+近纯白封闭背景口袋，天帝/观音白袍保留完整），统一 360×450 透明贴图、脚底基线对齐、身高 398–416，单张 webp 37–58KB，内嵌为 art/model{id}.webp。战斗仍走原 Figures 纹理浮雕网格动画（攻击/受击/摆动逻辑不变），仅贴图与按新模型估算的骨骼地标（头/腰/双手）/身高替换；贴图加载失败自动回退旧图集。布阵/演武 stand 显示（bodyArt）红将同步改用新模型，其他神将不变。源图与抠图脚本/检查图在 ~/workspace/yunhai-game/battle-models/red-v1/（make_cutouts.py、cutout-check.jpg 深底检查）。备份：backups/before-redmodels-1.5.0/。双版本安装包已重打，latest.yml/blockmap 已重新生成；安装包图标只用 NSIS 编译期 Icon，resedit 只嵌 stage 游戏 exe。验证：16 个内嵌脚本 + main/preload/update-layer node --check 全过；玩家版 GM 管理/无限充值均为 0；双版本 asar 内含 7 张 model 贴图；两安装包末尾 CRC 与 makensis 输出一致。未在 Windows 实机运行，开发者 装 GM 版进战斗/布阵看新模型。
- 加法池算法（开发者 设计）：最终属性=基础×(1+等级加成+升星加成+未来加成)，所有%按基础算、加完只乘一次、最后取整，先后顺序不影响结果。等级每级+1%（Lv1=+0%，Lv100=+99%），每次升星全属性+10%。满配（100级+15次升星）=基础×3.49，替代旧乘法（满级满星约39倍）。暴击伤害是独立乘区（暴击时在池子算完的伤害上再×(1+暴伤%)），不进池子。
- 碎片升星（开发者 设计）：重复神将转该神将专属碎片（红100/橙80/紫60/蓝40），每次升星花同等数量，只能给自己用。升星共15次：五星→五月亮→五太阳（★/🌙/☀ 显示+次数 n/15），每次生命/攻击/物防/法防加成+10%，满星+150%。星级只加数值，命座（机制）以后单独做。GM 星级字段改为升星次数 0–15（填0跟随玩家进度）。
- 背包（开发者 要求）：主页左侧入口下方新增「背包」，显示元宝/铜钱/招募卷轴/修为丹与各神将碎片（持有数/下次升星所需/升星进度，点查看跳神将详情），结构预留未来道具。
- 基础数值：56 位神将套用 神将基础数值设计.txt（每人不同、同档平均：红1600/260/70/70、橙1450/240/65/65、紫1350/225/60/60、蓝1251/205/55/55）；全员基础暴击率15%/暴伤80%（开发者 后续在GM逐个改），其他特色数值不变。详情「更多属性」新增生命/攻击/物防/法防加成%（池子总加成）。
- 存档迁移 v2→v3：旧星级 s（1–6）→升星次数 s-1，旧命魂按档位换碎片（1命魂=红100/橙80/紫60/蓝40），不亏；存档导入兼容 v2/v3 两种格式。GM 配置导出/导入与远程 heroes-config 不变（基础数值与暴击在配置内）。
- 关卡敌人：按 开发者 要求本版不动（敌方等级/星级缩放代码原样保留），新池子下难度手感待 开发者 后续处理。
- 修改文件：game/index.html（poolBonus/shardAmount/normRoster/starLabel、Rules.stat 池子、基础数值表、暴击默认值、背包、详情更多属性、养成/招募/仙市碎片文案、存档迁移、版本角标 1.5.0）、package.json、update-config.json、update-layer.js、scripts/installer-player.nsi、scripts/installer-dev.nsi、scripts/installer.nsi（1.5.0）、VERSION_LOG.md。备份：backups/before-pool-1.5.0/。
- 构建：玩家版 + DEV/GM 版 1.5.0 安装包、latest.yml、blockmap（dist/）；安装包图标只用 NSIS 编译期 Icon，resedit 只嵌 stage 游戏 exe（1.4.2 教训）。旧安装包保留。未发布 GitHub Release，开发者 先测试；发布仍须上传 exe+latest.yml+blockmap 三个文件。
- 验证：双版本 17/17 脚本 node --check 全过；玩家版 GM 管理/无限充值均为 0；无头测试全过（池子 Lv1=+0%/Lv100=+99%/满配+249%、56人基础数值同档平均对齐、旧存档迁移 红将6星3命魂→升星5次+300碎片、星月阳标签、碎片档位）。未在 Windows 实机运行。

## 游戏 1.4.2 — 2026-12-19（SYS-BATTLE/SYS-DATA/SYS-GM/SYS-UI 特色数值 + 物防/法防 + 删除速度 + 眩晕扩展，测试版未发布）
- 新增 6 个特色数值（开发者 批准，GM管理→神将属性→特色数值可改）：暴击率 critRate、暴伤 critDmg、闪避 dodge、反伤 reflect、吸血 lifesteal、命中 hit。普攻与绝技（含连击）均可暴击/被闪避；实际闪避=max(0, 闪避-命中)，没有上限（开发者 要求，闪避 100% 且对方命中 0 时永远打不中），闪避成功跳过该目标火烧/减怒；反伤按实际受到伤害反弹且不连锁、闪避不反伤；吸血按实际造成伤害回血。默认值按定位特色分配（刺客高暴击 孙悟空25%/+120%、罗刹女25%/+110%；灵巧高闪避 玉面狐狸20%；坦克高反伤 牛魔王/尸魔将军25%；魔妖高吸血 血魔25%最高；精准高命中 狄仁杰30%、李信25%），全表见 特色数值默认值-1.4.2.txt。召唤物特色数值均为 0。怒气回复已按 开发者 要求删除（战斗/GM/详情/默认值/导出均无，旧配置含 rageRegen 导入自动忽略）。
- 防御拆分为物防 pdef / 法防 mdef（开发者 要求），每位神将新增普攻类型 normalType 与绝技类型 skillType（各选物理/法术，GM 可改，可普攻物理、绝技法术；追击跟随触发它的普攻/绝技类型；详情页不显示类型）：人/妖/圣界默认物理（嬴政/白起/牛魔王/孙悟空/猪八戒等），仙/佛/冥/魔界默认法术（天帝/观音/阎王/白骨精等），例外如金吒/天兵/金刚/护法/钟馗/牛头/阿修罗女/尸魔将军/罗刹女/血魔为物理，上官婉儿/玉兔精/白鹿精/清风/明月/高翠兰/心魔为法术。伤害公式不变，普攻按普攻类型、绝技按绝技类型取目标物防或法防（破防同理）。物防/法防由旧防御换算并带倾斜（坦克双高、金刚/侍卫物防高、观音/唐僧法防高、魔界法防偏低），整体坦度接近旧版。战力公式改为生命/攻击/(物防+法防)/2。
- 神将详情页（开发者 要求）：主属性只显示生命/攻击/物防/法防，点「更多属性」展开特色数值，暴击率与暴伤分开两行，另有闪避/命中/吸血/反伤；不显示伤害类型。
- 删除速度（开发者 要求）：详情页、养成页、GM编辑、战力、帮助文案均不再有速度；行动顺序不变（仍按 1 至 6 号位交替、同号我方先手、召唤物最后）。内部 spd 字段仅作兼容保留，不显示不计战力。
- 眩晕扩展（开发者 要求）：新增晕三人 stunThree / 晕四人 stunFour / 晕五人 stunFive / 晕六人 stunSix（GM控制与连击页可改），语义与原晕一人/晕两人一致：六种概率互斥、相加不超过 100%，每次绝技一次判定决定晕几人（从高到低累计判定），人数不超过技能目标范围内活着的敌人，持续回合仍用眩晕回合 stunTurns。默认新字段均为 0，不改变现有神将技能（紫蓝技能草案未并入，开发者 未批准）。
- Logo/图标更新（开发者 指出 logo 没更新）：根因是打包产物不含 build/icon.png（窗口图标路径失效）且 Linux 构建 exe 未嵌入图标（默认 Electron 图标）。现用方形 logo 重新生成多尺寸 icon.ico（16/32/48/64/128/256）；窗口/任务栏图标改走 assets/icon.png（随包）；安装包与卸载程序图标为 logo；桌面/开始菜单快捷方式指向随包的 resources/icon.ico；并用 resedit（纯 JS，无需 Wine）在 Linux 上把 logo 图标嵌入玩家版与 DEV 版 exe 本体，资源管理器里 exe 本身也显示 logo。
- 配置兼容：新导出含全部新字段且不再含 spd/def/dmgType/rageRegen；旧配置导入自动转换（def→物防=法防=def，单一 dmgType→普攻类型=绝技类型，spd/rageRegen 忽略，缺失新数值/眩晕三至六人用默认值）；远程 heroes-config 同样经 Rules.check 转换。旧存档不受影响（神将规则与玩家进度分离）。
- 修改文件：game/index.html（Rules 范围/默认值/标签/校验/导入、战斗 hit/queueHits/fighter、详情更多属性展开/养成显示、GM 字段、文案、版本角标 1.4.2）、package.json、update-config.json、update-layer.js、scripts/installer-player.nsi、scripts/installer-dev.nsi、scripts/installer.nsi（1.4.2）、特色数值默认值-1.4.2.txt（新）、main.js（窗口图标路径）、build/icon.ico+assets/icon.ico+assets/icon.png（logo 多尺寸图标）、scripts/embed-icon.js（新，exe 图标嵌入）、electron-builder.player/dev.json（win icon + extraResources icon.ico）、VERSION_LOG.md。备份：backups/before-newstats-1.4.2/、backups/before-detail-revise-1.4.2/（开发者 反馈修订前）。
- 安装包修复（2026-12-19，开发者 实测 NSIS Error: Installer integrity check has failed）：根因是上一版构建在 makensis 生成安装包后，又用 resedit（scripts/embed-icon.js）把 logo 图标嵌入了安装包 exe 本体，改动了 NSIS stub，而 NSIS 的完整性 CRC（文件末尾 4 字节，编译时计算）覆盖 stub，运行时校验失败。修复：安装包图标只用 NSIS 编译期 Icon/UninstallIcon 指令（build/icon.ico），绝不对安装包 exe 做任何后处理；resedit 只用于打包前的 stage 游戏 exe（YunhaiXixing.exe / YunhaiXixingDEV.exe，logo 图标保留）；桌面快捷方式仍指向 resources/icon.ico。已用 makensis 重新生成玩家版+DEV/GM 版 1.4.2 安装包并重新生成 latest.yml/blockmap；验证：两安装包末尾 CRC 与 makensis 输出一致（玩家 0xA972AA88、GM 0x917FBA34，与坏包末尾 CRC 相同，证明坏包是编译后被改），NSIS 签名紧跟 PE stub 之后，安装包内含 6 尺寸 logo 图标（编译期嵌入）。教训：embed-icon.js 永远不要对 NSIS 安装包运行。
- 构建：玩家版 + DEV/GM 版 1.4.2 安装包、latest.yml、blockmap（见 dist/）；旧安装包保留。未发布 GitHub Release，开发者 先测试。发布时仍须上传 exe + latest.yml + blockmap 三个文件，玩家 1.4.1 打开游戏应自动更新到 1.4.2（端到端验证自动更新）。
- 验证：双版本 17/17 脚本 node --check 全过；玩家版 GM 管理/无限充值/百连/速度均为 0；无头模拟全过（56 位默认值齐全、导出无 spd/def 且往返一致、旧配置 def/spd/dmgType/rageRegen 转换、暴击事件与约 2 倍伤害、闪避无上限（100% 全闪）与命中抵消、反伤+吸血净值、普攻物理看物防/绝技法术看法防（同一神将）、详情页仅四项主属性+更多属性展开、整场战斗模拟、眩晕六人概率和校验/旧配置兼容/实战眩晕与回合数）。未在 Windows 实机运行。

## 游戏 1.4.1 — 2026-12-16（SYS-UPDATE 整包自动更新修复 + SYS-BUILD）
- 整包自动更新修复（开发者 批准）：此前自定义 NSIS 安装包不生成 latest.yml、打包产物缺 resources/app-update.yml，electron-updater 从未真正工作。现已补齐：玩家版打包内含 resources/app-update.yml（GitHub provider: xinyufan0824-collab/yunhai-xixing）；新增 scripts/make-update-artifacts.js，构建玩家安装包后生成 dist/latest.yml（version/files[url,sha512,size,blockMapSize]/path/sha512/releaseDate）与 dist/Yunhai-Xixing-Setup-<版本>.exe.blockmap（app-builder 内容分块，支持差分下载，失败自动回退整包下载）。
- 玩家体验：打开游戏约 4 秒后后台检查 GitHub 最新 Release，有新版自动后台下载（不打断游玩），下载完成弹窗中文提示「新版本已下载完成，现在重启游戏即可更新，存档不会受影响」，按钮「立即重启更新 / 稍后再说」；选稍后则下次打开再提示。离线/GitHub 不可达/无 latest.yml 时静默失败，绝不弹窗骚扰。DEV/GM 版仍禁用整包自动更新，避免覆盖 开发者 本地编辑。
- 安装程序适配自动更新：安装前先静默等待游戏进程退出（最多约 10 秒，自动更新重启时游戏正在退出），仍在运行才弹中文提示「游戏还开着，请先关掉再点重试」（不再出现看不懂的 Error opening file）；静默安装不弹窗；自动更新重启（--force-run）时装完自动重新打开游戏，普通手动安装照常打开。
- 发布说明（重要）：开发者 发布每个新版本时，GitHub Release 必须同时上传 3 个文件：Yunhai-Xixing-Setup-<版本>.exe + latest.yml + Yunhai-Xixing-Setup-<版本>.exe.blockmap，缺 latest.yml 玩家就收不到自动更新。玩家需手动安装 1.4.1 这一次，之后版本全部自动更新。
- 顺带恢复：此前取消的压缩尝试曾改动素材/版本号，本版已从 backups/before-sizeopt-1.4.0/ 恢复 1.4.0 原始素材与 game/index.html（内容与精细度不省略），仅叠加自动更新修复与版本号 1.4.1；Electron 语言包保留 en-US/zh-CN/zh-TW。
- 修改文件：main.js（setupAutoUpdate 中文弹窗/延迟检查/quitAndInstall(false,true)）、build/app-update.yml（新）、electron-builder.player.json（extraResources 放入 resources/app-update.yml）、scripts/make-update-artifacts.js（新）、scripts/installer-player.nsi、scripts/installer-dev.nsi、scripts/installer.nsi（1.4.1 + 等待退出/静默/force-run）、package.json、update-config.json、update-layer.js、game/index.html（版本角标 1.4.1）、splash.html（logo.png 恢复）、assets/（恢复原始素材）、VERSION_LOG.md。备份：backups/before-autoupdate-1.4.1/。
- 构建：玩家版 Yunhai-Xixing-Setup-1.4.1.exe + latest.yml + .blockmap；DEV/GM 版 Yunhai-Xixing-DEV-GM-Setup-1.4.1.exe。旧版本安装包保留回滚。未发布 GitHub Release，开发者 先测试后手动发布（安装包超过 Muse 上传上限）。
- 验证：node --check 全过；玩家版 GM 管理/无限充值/百连均为 0；latest.yml 的 sha512/size/blockMapSize 与安装包逐项核对一致，blockmap 可解析（6578 chunks）；asar 内 package.json 版本 1.4.1、含 anim 视频与 logo.png，stage resources 含 app-update.yml；用 electron-updater 的 GitHubProvider 对真实仓库做 feed 测试：能找到最新 tag v1.4.0 并尝试拉取其 latest.yml（当前 404，因 1.4.0 发布时未附 latest.yml，应用内静默忽略），resolveFiles 正确生成 1.4.1 安装包下载 URL。未在 Windows 实机验证 quitAndInstall 全流程；端到端证明需发布 1.4.1 后再发下一版（如 1.4.2）时观察 1.4.1 自动升级。

## 游戏 1.4.0 — 2026-12-16（SYS-RECRUIT 红将揭晓动态海报 + SYS-UI 页面音乐换曲）
- 招募揭晓动态海报：抽到红将放大揭晓时（StarLake arrival），有动态海报的红将（天帝 0、嬴政 5、牛魔王 10、观音 15、孙悟空 25）海报动起来——视频帧绘入揭晓 canvas 与静态海报完全相同的位置/尺寸/羽化边缘，静止构图不放大缩小，星湖特效/花瓣/文字仍在上层；视频在开场仪式期间预加载，揭晓时从头静音循环播放，下一位/跳过/结束时暂停并释放。十连多位橙/红依次揭晓顺序、点击继续/跳过、红将停留 2.66s/橙将 2.1s 时长均不变。橙将无视频维持静态揭晓；阎王（20）、白骨精（30）视频暂缺自动回退静态海报，补 assets/anim20.mp4、anim30.mp4 重新打包即生效。视频晚就绪时 0.3s 淡入避免硬切；prefers-reduced-motion 时不加载视频。
- 页面音乐换曲（开发者 试听选定 A B A A A A，Otomusu 免费商用免署名）：主页/大厅《皇帝宫殿》、招募（含结果页）《灯笼祭二胡》、战斗/七界演武/演武战斗《武侠月夜》、神将/布阵/图鉴/详情/养成《青瓷茶器竹林》、闯关地图《武侠旅路》、仙市《茶楼午后》。同曲页面共用同一播放实例切换不重播；不同曲目沿用原有淡出/淡入交叉；音量继续走设置 musicVolume；加载页《山魔王的宫殿》不变。历练任务/无限充值/胜利/惜败短曲保留原合成曲。
- 音乐处理：6 首完整版响度统一（-16 LUFS）、首尾 3 秒交叉淡化无缝循环、128kbps MP3 内嵌替换（单首约 2.6MB），删除被别名合并的旧内嵌曲目 8 首；game/index.html 由 46.7MB 增至 58.3MB（字符）。
- 修改文件：game/index.html（Paintings.animEl、StarLake.paintVideo/arrival/frame、Summon 预加载/播放/清理、ScorePlayer 曲目表/别名映射/内嵌音频、版本角标 1.4.0）、package.json、update-config.json、update-layer.js、scripts/installer-player.nsi、scripts/installer-dev.nsi、scripts/installer.nsi（1.4.0）、VERSION_LOG.md。备份：backups/before-reveal-anim-1.4.0/。
- 构建：DEV/GM + 玩家双版本安装包 1.4.0；1.3.0 及旧版本保留回滚。未发布 GitHub Release，开发者 先测试。
- 验证：双版本 17/17 脚本 node --check 全过；玩家版 GM 管理/无限充值/百连均为 0；逻辑测试全过（animEl 红将映射/橙紫蓝 null/减动效 null、十连揭晓顺序与停留时长、视频揭晓几何与静态一致、缺视频静态兜底、橙将静态）；内嵌音乐 10 首键名/文件头/曲名核对通过。未在 Windows 实机运行。

## 游戏 1.3.0 — 2026-12-16（SYS-UI 红将动态海报）
- 红将动态海报上线：天帝（0）、嬴政（5）、牛魔王（10）、观音（15）、孙悟空（25）共 5 位，图鉴/神将详情（及养成、GM 预览）点开后海报自动播放 12 秒丝滑无限循环（正放+倒放无缝衔接、静止构图不放大缩小、局内原图），同尺寸同位置覆盖静态海报，加载完成淡入；静态海报作 poster 与兜底。视频仅在详情打开时创建加载，不拖慢启动；尊重 prefers-reduced-motion（不自动播放）。
- 阎王（20）、白骨精（30）动态海报暂缺（视频生成额度/拦截）：代码已预留全部 7 位红将，文件命名 assets/anim20.mp4、assets/anim30.mp4 放进 assets/ 后重新打包即自动生效，无需改代码；缺文件时静态海报照常显示。
- 视频资产：assets/anim{id}.mp4，720×960、H.264、CRF24、faststart、无音轨，单支 2.4–3.3MB，5 支共约 14MB；安装包由约 118MB 增至约 132MB。离线单文件版不含视频，自动回退静态海报。
- 招募揭晓动画（StarLake canvas）未接动态海报：其 print() 按图片身份缓存画布，视频帧无法直接复用，强行接入有卡顿/时序风险；本版仅详情页，招募维持原揭晓。
- 修改文件：game/index.html（Paintings.animIds/animURL/animVideo + plate 覆盖层、.inkPrint video 样式、版本角标 1.3.0）、assets/anim0/5/10/15/25.mp4（新）、package.json、update-config.json、update-layer.js、scripts/installer-player.nsi、scripts/installer-dev.nsi、scripts/installer.nsi（1.3.0）、VERSION_LOG.md。备份：backups/before-animposter-1.3.0/。
- 构建：DEV/GM + 玩家双版本安装包 1.3.0；1.2.1 及旧版本保留回滚。未发布 GitHub Release，开发者 先测试。
- 验证：双版本 17/17 脚本 node --check 全过；玩家版 GM 管理/无限充值/百连均为 0；逻辑测试全过（0/5/10/15/25 视频标签+文件存在+autoplay/muted/loop/playsinline、20/30 缺文件静态兜底、非红将无视频）；双版本 asar 内含 5 支 anim 视频；安装包为真 NSIS PE32。未在 Windows 实机运行。

## 游戏 1.2.1 — 2026-12-16（SYS-UI/SYS-DATA/SYS-SAVE 图鉴外图统一 + 退役神将彻底删除，Bug 修复）
- 图鉴外图与内页不一致修复：21 位红/橙将的图鉴/列表缩略图原用旧图集（红将 redlords 裁切、橙将 seven 图集裁切），与点开后的 scroll 海报不是同一张图；现全部 56 位现行神将的外图统一为内页海报（scroll 图）裁切（以点开后为准），布阵站位图同步统一。战斗 3D 模型贴图（spirits 图集）未动。
- 退役神将彻底删除（开发者 2026-12-16 确认「拥有的也不要了」）：女儿国王（8）、九灵元圣（13）、金翅大鹏（18）、孟婆（23）、镇元大仙（28）、六耳猕猴（33）、百花仙子（4）、玄甲卫（9）、虎力大仙（14）、莲灯使（19）、忘川鬼差（24）、地涌夫人（34）从图鉴、我的神将、布阵、招募、七界演武、闯关、GM 下拉全部移除，不可见不可用。旧存档加载/导入/跨标签同步时自动清除其拥有等级、上阵位置与 GM 记录（上阵位变空；若整队皆退役则以孙悟空兜底）；ID 仅作内部墓碑保留存档索引，永不复用。
- 图鉴人数核实：每界正好 8 人（1 红 2 橙 3 紫 2 蓝），七界共 56 位，无退役神将混入。检查对照表：~/workspace/yunhai-game/codex-check-1.2.0.jpg。
- GM 配置导出改为仅 56 位现行神将；导入兼容旧版 35/55/68 位（其中退役神将条目自动忽略），远程 heroes-config 校验同步接受 56 位并忽略退役条目。
- 修改文件：game/index.html（Paintings.has/face/bodyArt 外图统一、purgeRetired 存档清除、图鉴筛选、GM 下拉/导出、更新层校验）、update-layer.js、package.json、update-config.json、scripts/installer-player.nsi、scripts/installer-dev.nsi、scripts/installer.nsi（1.2.1）、VERSION_LOG.md、HERO_IDS.md。备份：backups/before-codexfix-1.2.1/。
- 构建：DEV/GM + 玩家双版本安装包 1.2.1；1.2.0 及旧版本保留回滚。未发布 GitHub Release，开发者 先测试。
- 验证：双版本脚本 node --check 全过；玩家版 GM 管理/无限充值/百连均为 0；逻辑测试全过（每界 8 人 1/2/3/2、招募池 7/14/21/14 无退役、旧存档含退役拥有/上阵/GM 加载后清除、整队退役兜底、GM 导出 56 位且旧 68 位配置导入忽略退役）。未在 Windows 实机运行。

## 游戏 1.2.0 — 2026-12-16（SYS-DATA/SYS-SKILL/SYS-RECRUIT/SYS-UI 紫/蓝将扩充+图鉴排序，本次更新第 2、3 部分；含 1.1.1 加载页）
- 每界阵容改为红1橙2紫3蓝1（蓝将保留待重设），现行共 49 位。新增 20 位紫将追加永久 ID 35–54：电母、金吒、李信、蒙恬、上官婉儿、黑熊精、玉兔精、白鹿精、灵吉菩萨、阿难尊者、善财童子、钟馗、牛头、马面、清风、明月、高翠兰、阿修罗女、尸魔将军、罗刹女；雷公保留 ID 3。21 位紫将全部换新海报（本界背景、与红/橙将同尺寸立绘展示，900×900 webp 内嵌 scroll 图，另生成 spirits4/5 战斗图集）。
- 旧紫将女儿国王（8）、九灵元圣（13）、金翅大鹏（18）、孟婆（23）、镇元大仙（28）、六耳猕猴（33）退役：ID/数据/GM 编辑保留，已拥有的玩家可继续养成上阵；不再进入招募池、未拥有时图鉴、七界演武与闯关敌方阵容。狄仁杰为橙将，未动。
- 新紫将技能均为单体攻击占位（前排单体 325%，紫将档数值），开发者 后续在 GM管理 里细调；GM 导出含全部 55 位，导入兼容旧版 35 位配置；远程 heroes-config 校验同步接受 35/55。
- 阵营/稀有度改为显式 heroClan[]/heroTier[] 逐人标注；召唤物伪 ID 影魔/骷髅兵由 35/36 迁移至 900/901（避免与新神将冲突）。
- 存档兼容：旧存档 roster 35 位自动补齐至 55 位（含退役神将的拥有/上阵状态）；存档文件导入同样兼容。图鉴/设置/任务计数改为现行 49 位。
- 修改文件：game/index.html（神将数据/海报内嵌/招募池/存档迁移/GM 校验/图鉴计数/战斗召唤 ID/3D 图集）、package.json、update-config.json、update-layer.js、scripts/installer-player.nsi、scripts/installer-dev.nsi（1.2.0）、HERO_IDS.md、PROJECT_RULES.md、VERSION_LOG.md。
- 蓝将扩充（第 3 部分）：每界蓝将扩至 2 位，现行共 56 位（红1橙2紫3蓝2）。新增 13 位蓝将追加 ID 55–67：仙子、天兵、侍女、侍卫、小钻风、精细鬼、金刚、护法、地府鬼卒、勾魂使者、猴先锋、心魔、血魔；灵石猴保留 ID 29。14 位蓝将全部新海报同尺寸展示，战斗图集 spirits5 重生成、新增 spirits6。旧蓝将百花仙子（4）、玄甲卫（9）、虎力大仙（14）、莲灯使（19）、忘川鬼差（24）、地涌夫人（34）同法退役（共 12 位退役，定义 68 位）。新玩家初始阵容的玄甲卫/百花仙子改为侍卫/仙子，旧存档不受影响。新蓝将同为单体 325% 占位技能、蓝将档数值，GM 可调；蓝池 14 位、概率仍 59%。GM 导出 68 位，导入兼容 35/55/68。
- 图鉴/神将列表排序（SYS-UI）：按界分组（仙/人/妖/佛/冥/圣/魔，带界名标题行），界内红→橙→紫→蓝；GM 神将下拉同步界内稀有度排序。
- 构建：DEV/GM + 玩家双版本安装包 1.2.0；旧版本保留回滚。备份：backups/before-purple-1.2.0/、backups/before-blue-1.2.0/。未发布 GitHub Release，开发者 先测试。
- 验证：双版本 17/17 脚本 node --check 全过；玩家版 GM 管理/无限充值/百连均为 0；逻辑测试全过（每界红1橙2紫3蓝2、池 7/14/21/14、2 万抽无退役神将且覆盖全部 56 位、旧存档含退役神将迁移不崩、GM 配置 35/55/68 均可导入、演武/闯关敌方无退役、图鉴界内红橙紫蓝顺序）；asar 内含新海报与 1.2.0。未在 Windows 实机运行。

## 游戏 1.1.1 — 2026-12-16（SYS-UI/SYS-BUILD 加载页）
- 新增动态海报式加载页：启动立即显示 960×640 无边框海报窗（高清 Logo 原图 1536×1024 全幅清晰显示，同为 3:2 比例不拉伸不模糊），祥云漂移、金色光晕呼吸、光泽扫过、金色粒子上浮，底部金色加载条 +「加载中…」+ 版本号；深海军蓝底 #040a1c。
- 加载音乐：取游戏内嵌战斗曲《山魔王的宫殿》（格里格《培尔·金特》，强劲自信、逐渐加速）提取为 assets/loading.mp3，加载页自动播放、循环、0.9 秒淡入至 50% 音量，主窗口显示时 0.38 秒淡出停止；Electron autoplayPolicy=no-user-gesture-required。
- 主窗口隐藏至首帧渲染（ready-to-show）后显示并关闭加载窗，消除黑屏等待；20 秒兜底显示；加载失败时加载页显示错误提示并弹窗重试/退出。
- 游戏页内另加轻量加载遮罩（云海西行 + 加载条），DOMContentLoaded 后淡出移除，覆盖重载时的黑间隙。
- 修复版本角标：update-config/update-layer 默认值与游戏内注入层统一为当前版本（1.1.0 时角标误显 1.0.0）。
- 修改文件：main.js（splash 窗口/隐藏主窗/失败处理）、splash.html（新）、assets/logo.png（新，Logo 原图）、assets/loading.mp3（新，战斗曲提取）、game/index.html（加载遮罩+角标默认值）、package.json/update-config.json/update-layer.js（1.1.1）、electron-builder.player.json/electron-builder.dev.json（打包 splash+assets）、scripts/build-variants.js（复制 splash+assets 并清理旧资源）、scripts/installer-player.nsi/installer-dev.nsi（1.1.1）。
- 构建：DEV/GM + 玩家双版本安装包 1.1.1；旧版本文件保留回滚。备份：backups/before-loading-1.1.1/。未发布 GitHub Release，开发者 先测试。
- 验证：main.js/preload.js/update-layer.js/build-variants.js 与双版本游戏脚本 node --check 全过；asar 内含 splash.html 与 assets/logo.png；玩家版 GM管理/无限充值/百连均为 0。

## 游戏 1.1.0 — 2026-12-16（SYS-RECRUIT 招募更新）
- 概率：红将 1%、橙将 10%、紫将 30%、蓝将 59%（原红 7%/橙 25%/紫 38%/蓝 30%）。
- 红将保底：自上次红将起第 71 抽起红概率每抽 +2%（71 抽 3%、80 抽 21%、90 抽 41%、99 抽 59%），第 100 抽必出红将；抽到红将重新计数。公式：count≤70 时 1%，71–99 时 1%+(count-70)×2%，≥100 时 100%。
- 十连必出橙将或红将（前 9 抽无橙/红时第 10 抽保底，红保底优先）。去掉百连，仅保留单抽+十连。
- 招募动画：十连中每一位橙将/红将都依次放大揭晓（原仅第一位橙将放大）；无橙/红时仍揭晓最佳一位。紫/蓝神将本身未改（开发者 后续重设）。
- 招募界面显示距红将保底抽数；招募规则弹窗同步新概率。存档 pity 上限 30→100，旧存档（pity≤29）兼容。
- 修改文件：game/index.html（draws/招募界面/规则弹窗/StarLake.cast+hold）、package.json（1.1.0）、scripts/installer-player.nsi、scripts/installer-dev.nsi（1.1.0，exe 以 ASCII 名暂存 + /oname 还原中文名，绕开 makensis 中文路径崩溃）。
- 构建：DEV/GM + 玩家双版本 zip 与安装包 1.1.0；1.0.0 文件保留回滚。备份：backups/game-index-1.0.0-before-recruit-1.1.0.html。
- 验证：双版本脚本 node --check 全过；玩家版 GM管理/无限充值/百连均为 0；模拟抽卡早期红 0.99%/橙 9.90%/紫 30.02%/蓝 59.09%，100 抽必红，十连保底 50000 次模拟 0 失败，平均约 54 抽出红。

## 游戏 1.0.0 — 2026-12-16
- 首个独立 PC 版：Electron 打包（1280×720，F11 全屏），脱离 ChatGPT 托管。
- 双版本：DEV/GM 版（开发者 专用，含 GM管理/无限充值/神将编辑，不自动更新覆盖本地编辑）+ 玩家版（移除 GM/无限充值入口与命令，远程配置自动更新开启）。
- Windows 安装包（NSIS，桌面快捷方式）：Yunhai-Xixing-Setup-1.0.0.exe / Yunhai-Xixing-DEV-GM-Setup-1.0.0.exe；另有 zip 便携版。
- GitHub 更新通道：xinyufan0824-collab/yunhai-xixing，heroes-config.json 远程神将配置拉取（SYS-UPDATE），整包更新走 GitHub Releases。
- 新 Logo（金色云海西行书法 + 金箍棒 + 祥云）及方形图标。
- 修改文件：app-project/（main.js、preload.js、update-layer.js、scripts/build-variants.js、electron-builder.*.json、game/index.html 注入更新层与双版本守卫）。

## 神将配置 v1 — 2026-12-16
- heroes-config.json 模板上线（version=1，heroes 为空，玩家版安全忽略）。
- 下一步：开发者 在 GM 版导出配置后，以 v2 发布真实数值。

## 文档 Phase 1 — 2026-12-16
- 新增 PROJECT_RULES.md（十条规则+系统代号）、HERO_IDS.md（35 位神将永久 ID）、VERSION_LOG.md。本阶段无游戏代码改动。

## 已知问题 (Known issues)
- 安装包未签名：Windows SmartScreen 提示「Windows 已保护你的电脑」，需点「更多信息 → 仍要运行」。
- Linux 构建的 .exe 图标仍为默认 Electron 图标（Logo 已入项目，Windows/Wine 构建时嵌入）。
- 玩家版经济未再平衡：移除无限充值后，元宝产出/价格需平衡一轮再发布。
- 玩家版内 GM 代码仍存在但不可达（无入口、命令守卫、文案清除）；彻底删除留待模块化阶段。
- 整包自动更新已于 1.4.1 修复（latest.yml + blockmap + app-update.yml）；每个 Release 必须同时上传安装包、latest.yml、.blockmap 三个文件。1.4.1 需玩家手动安装一次，之后自动。Windows 实机 quitAndInstall 全流程待下一版发布时端到端验证。
- 玩家存档为本机存储，无云存档同步。
