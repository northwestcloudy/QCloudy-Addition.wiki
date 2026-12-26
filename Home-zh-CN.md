# Skytility Wiki（简体中文）

[English](https://github.com/northwestcloudy/Skytility/wiki/Home) · [Modrinth](https://modrinth.com/mod/skytility) · [下载已发布版本](https://github.com/northwestcloudy/Skytility/releases) · [反馈问题](https://github.com/northwestcloudy/Skytility/issues)

![Skytility 图标](https://raw.githubusercontent.com/northwestcloudy/Skytility/main/src/main/resources/assets/qcloudy_addition/icon.png)

Skytility（原 QCloudy Addition，简称 QCA）是仅在客户端运行的 Hypixel SkyBlock Fabric 模组。你可以用它规划 Shard 合成路线、在地牢转场时查看出战宠物、追踪岛屿天气和调整 HUD。按 **O** 打开设置，界面支持英文和简体中文。

> **更名与配置**　0.3.13 正式版的文件名仍使用原名。Skytility 沿用相同的 Fabric ID，直接读取已有的 `config/qcloudy_addition.json`。升级时保留配置，替换旧 JAR，两个名称的安装包只留一份。
>
> **本指南适用于 0.3.13，支持 Minecraft 26.2 与 26.3。** 已公开的安装包以 [GitHub Releases](https://github.com/northwestcloudy/Skytility/releases) 为准。旧版本的安装要求可能不同。
>
> **狼 Slayer 辅助**在新配置中默认关闭。它会使用隐身 Boss 的位置判断可见的附身狼，可能违反服务器规则。从 Alpha 升级后请[核对开关状态](#slayer)。

Skytility 是独立社区项目，与 Hypixel、Mojang、Microsoft 及兼容模组的作者均无隶属或官方认可关系。

> **实验功能**　统一设置编辑和统一 HUD 编辑默认关闭。开启前请备份设置，其他模组更新后请在原模组的编辑器中核对修改。

## 目录

- [安装](#安装)
- [开发版功能](#开发版功能)
- [自 Release 0.3.9 以来的变化](#自-release-039-以来的变化)
- [打开模组](#打开模组)
- [设置、语言与 HUD 编辑](#设置语言与-hud-编辑)
- [功能指南](#功能指南)
  - [地牢组队与终端](#地牢) · [狼 Slayer](#slayer) · [聊天与组队](#聊天与组队)
- [Attribute Shard 指南与规划器](#attribute-shard-指南与规划器)
- [兼容 SkyBlock 模组的统一控制](#兼容-skyblock-模组的统一控制)
- [纯客户端与安全边界](#纯客户端与安全边界)
- [命令与对外操作](#命令与对外操作)
- [本地保存的数据](#本地保存的数据)
- [兼容性与故障排查](#兼容性与故障排查)
- [报告 Bug](#报告-bug)
- [验证、许可证与致谢](#验证许可证与致谢)

## 安装

两个版本都需要 **Java 25**。下表列出 QCloudy Addition 0.3.13 对各版本的最低依赖要求。

| Minecraft | Fabric Loader | Fabric API | 安装 JAR |
| --- | --- | --- | --- |
| 26.2 | 0.19.3 | 0.154.2+26.2 | `QCloudy_Addition-0.3.13+26.2-Release.jar` |
| 26.3 | 0.20.1 | 0.166.2+26.3 | `QCloudy_Addition-0.3.13+26.3-Release.jar` |

1. 安装与 Minecraft 版本对应的 Fabric Loader 和 Fabric API。
2. 在 [Releases](https://github.com/northwestcloudy/Skytility/releases) 中展开 **Assets**，确认该版本提供对应的安装包。使用 26.1.2 的玩家请选明确支持该版本的历史构建。
3. 在游戏实例的 `mods` 文件夹中只保留一份与游戏版本匹配的安装包。升级时移出旧包，源码包 `-sources.jar` 请放在 `mods` 之外。
4. 启动游戏，按 **O** 打开设置。26.3 版保留原有快捷键设置。

Skytility 独立运行不需要 SkyHanni、Skyblocker、Firmament、BabyZombieAddons、Feesh 或 Mod Menu。Mod Menu 只会额外提供一个进入 Skytility 设置的入口。

## 开发版功能

**Skytility `0.3.14-alpha21+26.3` · Minecraft 26.3**。以下内容供 Alpha 测试用户参考。上方的 0.3.13 正式版尚未包含这些改动。

- **玩家外观**　可分别调整第三人称头身比例和第一人称双手位置。自己的第三人称名牌随模型高度移动。
- **名牌过滤**　可隐藏普通生物名牌，保留 Boss、小 Boss 和已识别的任务目标。狼 Slayer 另有独立开关，可隐藏召唤狼名牌和归属行，保留本体名称与血量。
- **Fairy Soul 点位**　原开关新增 Hub、Golemforge 和 Deep Caverns 三个区域。
- **外置资源包**　在「选项 → 资源包」启用已适配的 `.qca.zip` 或 `.qca` 包，可以精简 SkyBlock 箱式菜单，保留按钮、输入格和背包。
- **快捷指令**　`/cave` 和 `/warp cave` 会发送 `/warp restless_cave`。开启「中键执行 /ld」后，在没有打开任何界面时按一下中键即可执行一次 `/ld`。
- **[F7/M7 终端](#地牢)**　开启「终端中键点击」后，Name 的普通左键和右键均可转为中键。Match 保留左右键正反向切色。

[开发版功能总览](https://github.com/northwestcloudy/Skytility/blob/main/docs/FEATURES_zh_CN.md) · [逐版更新记录](https://github.com/northwestcloudy/Skytility/blob/main/CHANGELOG_zh_CN.md)

## 自 Release 0.3.9 以来的变化

- **地牢**新增入队资料卡、逐层入队规则、独立的 F7/M7 终端开关和同局重连宠物恢复。
- **狼 Slayer** 用一个开关控制本人可见 Boss 与 Sven T5 附身狼的高亮。每次触发结茧后重新核对 Boss 归属。
- **岛屿天气**结合 11 个岛屿的计分板图标判断天气。Shard Lab 包含 324 个 Shard，可从 `api.qcloudy.net` 获取 Bazaar 价格。
- **聊天与组队**支持频道切换、接受邀请、指令权限与白名单。战斗设置新增免死提醒和独立冷却显示。
- **版本提醒**仅推荐适配当前 Minecraft 的更新正式版。0.3.9 尚未内置此检查，升级需要手动下载安装。
- 0.3.13 使用 Minecraft 原有的方块模型加载方式，未内置实验性的末地资源包。

详细历史见[中文更新日志](https://github.com/northwestcloudy/Skytility/blob/main/CHANGELOG_zh_CN.md)。

## 打开模组

可以通过以下方式打开设置：

- 默认按 `O`。0.3.13 可在 **控制 → 按键绑定 → QCloudy Addition** 中重新绑定。开发版的分类名为 **Skytility**。
- 输入 `/qca` 或 `/qc`。
- 在 Mod Menu 中选择 **QCloudy_Addition**（0.3.13）或 **Skytility**（开发版）。

从 `0.3.14-alpha20+26.3` 起，开发版还支持 `/skytility`。这些设置命令仅在名称未被其他客户端命令占用时注册，只打开本地界面，不会发送给 Hypixel。

输入 `/qshard [英文搜索内容]` 可以打开离线 Attribute Shard 指南，并预先填入搜索内容。

## 设置、语言与 HUD 编辑

### 按功能分类

左侧栏只显示当前至少拥有一个可用功能的分类，并对显示出来的分类保持以下顺序：

1. 通用
2. 地图
3. 物品与菜单
4. 战斗
5. 地牢
6. Slayer
7. 挖矿
8. 耕种
9. 砍树
10. 钓鱼
11. 狩猎
12. Rift
13. 活动

Safari 是狩猎下的可折叠分组，Garden 属于 Farming，Crimson Isle 与 Kuudra 属于战斗。钓鱼中的下级组命名为**咬钩提示**，不再出现“钓鱼 → 钓鱼”。同一个功能只归属于一个位置，不会在多个分类中重复出现。可折叠分组默认收起。

### 功能卡片

- 左键点击卡片：开启或关闭功能。
- 开启后，卡片左侧显示蓝色条。
- 右键点击有可调选项的卡片即可打开设置。没有可调选项的功能不会打开空白页。
- 二级菜单不重复显示一级菜单已经拥有的总开关。
- 大范围数值使用可拖动滑块。功能音量统一为 0–100%，除非另有说明，默认 64%。
- 可编辑颜色使用统一 RGB/HSV 选择器、预设颜色；所有背景颜色都可以选择完全透明。
- 热键可使用键盘、鼠标按键以及 Ctrl/Shift/Alt/Cmd-Super 组合。监听按键时按 `Esc`、Backspace 或 Delete 可以清空绑定。

### 语言

模组默认显示英文，可在 Skytility 设置中切换为简体中文。

语言选项只翻译 Skytility 自己的界面。Hypixel 提供的物品、任务、地点、宠物、皮肤、宠物配件，以及玩家重命名的 HOTM 预设都会保留客户端收到的原始名称。这样可以避免错误翻译，也能保证搜索与游戏内名称一致。

### 编辑 HUD

点击设置界面左下角的 **编辑 HUD**。

- 只有“已开启、当前已加载、并且确实有可见内容”的 HUD 才能编辑。
- 拖动面板可以移动位置。
- 像桌面窗口一样拖动边框或角落可以缩放。
- 每个 HUD 单独保存 50–200% 的缩放。
- HUD 上的小齿轮会打开该 HUD 自己的设置。
- 松开鼠标时保存位置与缩放，重启后仍然保留。
- 每个 HUD 可以单独设置背景颜色/透明度、边框是否显示、边框宽度/颜色、标题颜色、粗体和文字阴影。
- 当 HUD 没有任何可见内容时，整个面板都不会渲染，不会留下空标题、空边框或空背景。

## 功能指南

### 通用

- **界面动画**控制 Skytility 本地菜单的过渡动画。
- **预警总静音**可以统一关闭 Skytility 的警告声音，而不强制关闭所有视觉提示。
- **手动重连**在连接失败与断开连接界面添加一个正常大小的“重连”按钮。只有玩家点击后才会连接，没有倒计时、循环或自动重试。
- **聊天偷窥**在按住自定义按键或组合键时临时展开已经收到的聊天记录。鼠标滚轮可以选择滚动聊天，或继续控制快捷栏。

#### 聊天与组队

- 频道按钮会保留草稿，等 Hypixel 确认后再显示新频道。支持 All、Party、Guild、Co-op，Officer 另有开关。
- **组队邀请自动接受**默认关闭。可选择好友或白名单玩家。好友与公会成员身份以客户端收到的完整列表为准。
- **快速组队指令**可以响应 Party Chat 中符合条件的 `!` 指令。可分别设置 `!warp` 和其他指令的受众，并设置本人触发和白名单。手动输入的 `//` 快捷指令支持玩家名补全。开启自动操作前请查看[命令与对外操作](#命令与对外操作)。

### 地图

- **Dwarven Mines 地图**使用给定的单层 12 区域概览图和实时红色箭头。一个连续变换只把玩家实时的 **X/Z 两个坐标**映射到背景；Y 坐标与计分板上的子区域名称被明确忽略。指针表达的是大致可视位置，而不是精确到方块的测绘坐标。因此位于 The Mist 上方的桥梁不会切换到另一个楼层或区域算法。
- **Glacite Tunnels 地图**根据玩家本地 Y 坐标选择低、中、高三张地图；所有层共用一个坐标系，地点标签会自动避让。
- **Fairy Soul 路标**是地图分类中的一个统一功能，包含内置的 Torrhus 与 Safari 坐标。该功能默认关闭；开启后两个坐标组会同时启用。粉色信标在收到与最近坐标匹配的“已找到/已经找到”确认后消失。

地图点位名称统一使用官方英文名称。

### 物品与菜单

- **已装备宠物 HUD**显示收到的宠物等级、按品质着色的名字、真实宠物/皮肤头、经验进度、距离满级经验、可选皮肤名和宠物配件。支持 200 级 Dragon 曲线以及 Ancient Golden Dragon 溢出等级。宠物满级时只隐藏多余的“距离满级”一行，不会隐藏配件。
- **地牢重连**时，同一账号重回同一局可恢复未满十分钟的出战宠物记录，即使重启过游戏也能恢复。HUD 标注「宠物（重连缓存）」，服务器新信息优先。Dungeon Hub 和已确认不同的档案不会使用这条缓存。无需打开 Pets 菜单。
- **宠物详情**支持 SPECIAL 和 VERY_SPECIAL Phoenix。不同 Precursor Drone 的 Drone Mods 分开记录。
- **Century Cake 计时**追踪 20 种效果各自的现实 48 小时有效期。输入 `/cake` 查看剩余时间，同时到期的效果会合并提醒。
- **Attribute Shard 指南与规划器**支持离线浏览 324 个 Shard、直接配方、用途、多步规划、仓库和 Fusion Lines，详见下方独立章节。
- **物品时间戳**显示客户端观察到的物品创建时间。
- **保存光标位置**为支持的菜单恢复设定的鼠标位置。
- **AOTE/AOTV 声音**可以让 Instant Transmission 与 Etherwarp 保留原声或改用本地声音预设，音量为 0–100%，默认 64%。Skytility 不改变传送距离、冷却、移动、数据包或物品使用逻辑。

已移除通用菜单中键转换、槽位锁定和 Storage 覆盖。[F7/M7 终端开关](#地牢)独立控制，只适用于指定原版容器。

### 战斗

- **Ender Dragon 高亮**在玩家位于 The End 或 Dragon's Nest 时，把客户端收到的 Hypixel Ender Dragon 加入 Minecraft 原版轮廓渲染；颜色可自定义。
- **Power Orb 与 SOS 消失提醒**通过本人精确消失聊天识别 Radiant、Mana Flux、Overflux、Plasmaflux Power Orb。Warning、Alert、SOS Flare 不再使用错误的聊天假设，而是由精确道具使用建立候选、成功放置音效确认，再启动本地三分钟生命周期。放置失败、实体卸载、玩家距离和增益范围都不会触发提醒。Power Orb、Flare、中央大字、音效和 0–100% 音量可分别设置；音量默认 64%。
- **Crimson Isle 阵营任务**读取收到的 `Faction Quests:` Tab 区块，显示未完成任务的原始名称和进度；已完成任务不会显示。
- 已安装外部模组中能被实时识别且具备安全读写能力的 Crimson Isle 与 Kuudra 功能，会作为战斗的下级分组出现；不再要求版本号完全匹配。
- **免死提醒**和 Spirit Mask、Bonzo’s Mask、Phoenix 三个独立冷却 HUD 默认关闭，可分别开启。

### 地牢

**地牢玩家快速查看**默认开启。Dungeon Finder 提示新人入队后，聊天卡片会显示 Catacombs、职业等级、所选档案的 Secrets 和平均值、招募楼层记录、装备与历史最高 Magical Power。悬停可查看详情。已有队员和普通手动入队者不参与查询。

**入队规则**可在 F1–F7 与 M1–M7 分别配置。Entrance 只显示卡片。可按楼层设置最低通关次数、禁止重复职业、最快时间、平均 Secrets、Magical Power 和装备要求。每条规则和自动操作总开关均默认关闭。开启自动移除需要确认。

- Skytility 先核对本人的招募、发布楼层和新成员。职业证据不足只会阻止重复职业（DUPE）判断。仅缺少信息不会踢人。
- 若另有独立规则明确失败，Skytility 仍需复核招募、楼层、生效的规则和当前会话，并通过最新 PartyInfo 确认你仍是队长且新人仍在队伍内，才能发送一次踢人指令。

**地牢 → 终端 → 终端中键点击**默认关闭。以下规则适用于 0.3.13 正式版。仅在确认 F7/M7 的原版终端中，空光标对有物品的题目槽位按一次普通左键，才会替换为一次中键。支持 Order、Name、Panes、Same Color/Rubix 和 Melody。Color、右键、Shift 点击、拖拽和背包格不变。答案与时机由你决定，其他模组的自定义终端界面可能不适用。

> **开发版差异**　从 0.3.14 Alpha 19 起，Match（Same Color / Rubix）保留原生左右键，分别正向和反向切色。从 Alpha 21 起，首字母终端 Name（`What starts with`）的五行和六行布局均支持普通左键或右键转一次中键。其他终端不转换右键。

### Slayer

打开 **Slayer → 狼 Slayer → Wolf Slayer辅助**。一个开关控制本人可见 Boss 和附身狼的青色高亮。狼 Slayer 没有独立的 HUD。

- **P1** 先用轮廓预告可能的附身狼，确认后再给目标染上青色。
- **P2** 独立判断落点，兼容位置和血量以不同顺序更新。不会画出隐身本体，检测到遮挡时暂停高亮。
- **蜘蛛腰带（The Primordial）** 可连续触发结茧。最近确认过本人的 Boss 且收到结茧专属提示时，Skytility 会清除旧目标，最多等待 15 秒。新目标必须是同阶可见 Boss，且本人名牌匹配。
- **从 Alpha 升级**时，原先任一高亮已生效，就会开启整项辅助。旧总开关关闭或只开过 HUD 的配置保持关闭。

> **服规风险**　该功能在新配置中默认关闭。它会使用隐身 Boss 的位置，可能违反服务器规则。使用 Gyrokinetic Wand 聚怪也可能造成误判。若要避免风险，请保持关闭。

若目标突然不亮，请在切换世界前输入 `/qcawolf status`，记录当前阶段、是否刚触发结茧和目标是否可见。

### 挖矿

- **挖矿任务与粉尘**读取 Dwarven Mines、Crystal Hollows、Glacite Tunnels 和 Glacite Mineshafts 中客户端收到的 Tab 数据。
- Crystal Hollows 的 `Jungle` 使用完整地点名匹配，因此 The Park 的 `Jungle Island` 不会触发该 HUD。
- Commission 名称完整显示，并使用单独测量宽度的进度条。
- 进度可以显示为保留一位小数的百分比，或 current/target 数值。
- Mithril、Gemstone 与 Glacite Powder 分开追踪。
- 可选的 `HOTM: <预设名>` 一行会记住在相关菜单中观察到的 Heart of the Mountain 预设。

### 耕种

已安装外部模组中通过实时能力检测的 Garden 与 Farming 功能会显示在这里。Skytility 只合并真正等价的功能；即使价格提示、利润统计和任务追踪都与 Farming 有关，它们也不会被错误合并成同一个开关。

### 砍树

- **Torrhus Chapter 与资源**在一个可换行 HUD 中组合显示当前 Helia Chapter、完整任务/进度、Forest Whispers、Desert Whispers、Forest Essence、Safari Essence、Sweep 和 Forest Fortune。
- **Galatea 追踪**使用独立设置显示 Hina Chapter 与 Agatha's Contest，并遵循相同的内容与空面板规则。
- **Tree Critter 计时**读取已加载 Tree Protection Order 名牌上服务器显示的准确倒计时，不自行猜测或启动一个本地计时器。
- **Miria 与 Agatha Contest 信息**可以显示下一档、距离下一档还差多少，以及预计 Safari Ticket；不会重复计分板已有的比赛计时。
- **Benefactor 状态**只从范围明确的 Tab、计分板、聊天和玩家实际打开的菜单内容组合获得。
- **Tree Gift 提醒**必须先确认属于本地玩家的奖励区块。配置的稀有物品和准确生物提示可以显示屏幕中央文字并播放本地声音；旁边其他玩家单独出现的公共提示不会触发。
- **Mango Dye** 有独立的 Tree Gift 提醒开关。

### 钓鱼

- 钓鱼功能归入**咬钩提示**下级组，而不是再次使用“钓鱼”作为组名。
- **钓鱼上钩声音**默认关闭。
- 它把附近收到的准确 `!!!` 标记与本地玩家的水钓浮标，或范围受限的 Hypixel 岩浆钓鱼浮标表现进行关联。
- 每根鱼竿只播放一次内置 Ciallo 声音，音量 0–100%，默认 64%。
- 收杆不会再次播放，也不会重新触发本次提示。
- Skytility 永远不会自动抛竿或收杆。

### 狩猎

- **Beeheemoth 辅助**提供可自定义轮廓、临时黄色生成信标和独立 Beeheemoth 声音控制。玩家靠近、收到自己的抓捕确认或实体消失时，信标会被移除。
- **Lasso REEL 提示音**在本地玩家收到的 Lasso 状态首次变为准确 `REEL` 时播放一次。
- **Critter Behavior Assistant**根据已记录的 Critter 机制显示范围受限的屏幕中央提示。

#### Safari 下级分组

- **Safari Run Dashboard**追踪本轮时间和 Ticket Tier。“本轮捕获 Shard 统计”是独立开关，默认关闭。
- **Safari Run Critterdex**按 Cavern、Forest、Haunted 和 Icy 分类显示本轮已捕获/缺失进度，名称不会被省略。
- **Critter 高亮**按照官方 Shard 品质给真实可见实体着色，不穿墙显示；抓捕用 Armor Stand 道具会被排除。
- **Cold Safety**提供可调整的第一/第二次预警（默认 80/90），以及可选的最近已加载篝火信标；Cold 开始下降后信标关闭。
- **Doomspiral 就绪**在玩家拥有至少 4 个 Soothing Incense 时提醒；**Warden 就绪**在本地可见抓捕冷却进入就绪状态时提醒。
- **Sparkling、Floor Drop 与 Quest Item 辅助**只使用收到的聊天、可见名称/实体、附近已经加载的方块和本地物品栏。
- **Wumpa HUD**接受玩家本人和队友 Loot Share 的 8 个 Icy 前置捕获；全部完成后改为显示 `Wumpa: Spawned`。红色移动/碰撞预测为可选功能，默认关闭。
- **Snoozle 墙覆盖**只给附近符合条件且暴露在外的墙面着色，颜色可自定义。
- **Safari Belt Tooltip**显示客户端确认的四个 milestone 等级和属性加成，并按本地账号/Profile 保存已确认进度。
- **Safari Eagle** 根据实际看到的商店或 Safari Widget 信息显示解锁状态、是否在场和品质。

### Rift

该分类预留给能够通过实时能力检测的兼容外部功能。没有发现可安全使用的实现时，Skytility 会隐藏对应分组。

### 活动

- **活动 → 岛屿天气 → 岛屿天气 HUD** 根据当前岛屿与计分板天气图标判断天气，容忍短暂闪烁。超过 15 秒未收到有效图标或切岛后清空旧内容。仅凭图标不推算倒计时。

## Attribute Shard 指南与规划器

Shard 系统完全是只读信息工具。Skytility 不会点击 Fusion 菜单、选择产物、移动物品、发送 `/hb` 或执行任何 Fusion。

### 指南

离线目录内置 324 个 Attribute Shard 和各自的图标，包含 Chocobun、Folf、Flora 和 Packrat。

- 可以按官方英文名、Shard ID、效果、品质、分类、家族、Skill、生物类型或获取方式搜索。
- **Details** 显示效果、语义分类、所有内置的自然获取方式，并明确标记只能通过 Fusion 获得的 Shard。
- **Recipes** 显示所有可以产出目标 Shard 的有序输入组合；Queen Bee 等同时拥有自然来源与 Fusion 配方的 Shard 也包含在内。
- **Uses** 显示当前 Shard 可以作为输入参与的所有配方。
- 配方卡保留左右输入顺序、所需数量、最多三个可选产物、ID/Chameleon/Special 产量和 Pure Reptile 翻倍说明。
- 可以点击的 Shard 名字在悬停时加深并加下划线；品质与语义信息使用对应的 SkyBlock/Minecraft 颜色。
- 如果客户端已经收到匹配的真实 ItemStack，则真实物品渲染优先；否则使用内置的对应 ID 图标。

指南数据与图标已随 JAR 打包，浏览指南无需联网。

### 规划器页面

- **Plan：**输入目标 Shard 与数量，生成有边界限制的多步 Fusion Tree。
- **Recipes：**分别设置输入和输出过滤条件，查看直接有序配方关系。
- **Shards：**查看效果、家族、Skill、生物类型、获取方式、默认每小时获取速度，以及自定义本地速度。
- **Fusion Lines：**查看 ID、Special 与 Chameleon 路线；节点可点击、可拖动，位置保存在本地。
- **Warehouse：**使用玩家实际打开的 Hunting Box 页面中观察到的 Shard 数量。
- **Settings：**设置路线模式、价格侧、操作时间假设、Kuudra/Kraken 参数、是否使用仓库等。

规划支持 Fastest/最快或 Cheapest/最便宜、Normal 或 Ironman、其他候选配方，以及只显示汇总材料的 **Materials Only**。Ironman 永远不使用 Bazaar。Kraken 计算可以纳入 Kuudra Tier、通关时间、coins/hour 机会成本、Key 成本和停顿时间。

规划器可从 `api.qcloudy.net` 请求 Bazaar 价格快照。获取成本按即时买入价计算，变现按即时卖出价计算，缺失价格保持未知。服务不可用时，离线指南、Ironman 模式、获取速度、Fusion Lines 和仓库仍可使用。

仓库只读取当前打开的 Hunting Box 页面中可见的 Shard ID 和准确 `Owned: N Shards` lore。它不会输入 `/hb`、切换页面、点击槽位、读取隐藏物品栏或自动执行规划。

## 兼容 SkyBlock 模组的统一控制

Skytility 可从以下已安装模组中识别支持的设置与 HUD。

- SkyHanni
- Skyblocker
- Firmament
- BabyZombieAddons
- Feesh

这些模组都是可选项，不是 Skytility 的编译或运行依赖。

> **请谨慎使用：**两个统一编辑器都是实验性概念测试，并非稳定兼容承诺，且默认关闭。请保留配置备份，并在提供方原生编辑器中核对任何重要设置或 HUD 改动。

Feesh 适配会配对其实时公开委托属性 getter/setter，并通过 Feesh 自己的路径保存。只有已启用、条件成立且存在内容的 Overlay 才会进入“编辑 HUD”，Skytility 会正确换算 LEFT/CENTER/RIGHT 锚点，并编辑缩放/对齐及调用 Feesh 原生持久化。含义不明确的设置或变化的 HUD 契约会被省略，只显示在“兼容性缺失报告”中。

“通用”中有两个相互独立的总开关。“统一设置编辑”控制第三方设置的探测与编辑；“统一 HUD 编辑”控制第三方 HUD 的探测、位置与缩放编辑。两者均默认关闭。每一次提供方扫描都必须经过第二次确认：首次开启但没有有效会话快照时，以及每一次 Refresh，都会先显示对应范围的确认窗口。取消首次确认会保持总开关关闭；取消 Refresh 会保留上一份有效快照；重启后恢复为开启的开关不会静默扫描。确认后才会打开可视化进度页。设置页只显示设置数量，HUD 页只显示 HUD 数量，不显示未安装模组。两个开关都关闭时会取消待处理工作并卸载会话快照，不会关闭 Skytility 自身设置或 HUD。

当多个受支持模组实现完全相同的功能时，Skytility 只显示一张功能卡片。二级菜单最上方是提供者选择。比如选择 SkyHanni 后，该卡片将控制 SkyHanni 对应实现；开启时只关闭其他模组中定义完全一致的功能。然后同一个二级菜单会显示该 SkyHanni 功能中可以安全编辑的原生设置。

Skytility 直接修改已加载提供者的本地实时配置对象，并调用该模组自己的保存方式。它不会修改未加载模组的原始配置文件。已识别的布尔值、枚举、范围数值、HUD 位置和缩放可以在 Skytility 中显示；不安全或复杂的颜色/热键对象仍保留在对应模组自己的编辑器中。

启用 HUD 总开关后，提供者拥有的 HUD 才会出现在 **编辑 HUD** 中，并标明来源模组；松开鼠标时才写入修改。

提供方版本号不再作为白名单。只有玩家明确确认首次扫描或 Refresh 后，Skytility 才会探测已安装提供方中能够识别的配置与保存能力；普通打开设置菜单或编辑器不会扫描。分类先使用原生路径和已验证规则，只有剩余未分类元数据进入固定本地分类器；置信度不足就不分类。因此普通版本更新后，结构仍兼容的原有功能可继续编辑；无法安全理解的新结构会被省略。提供方未安装或必需根对象/保存契约缺失时会安全关闭对应适配器，不影响 Skytility 自身功能。

**通用 → 兼容模组** 下的 **兼容性缺失报告** 是只读信息卡，不属于功能。它没有开关或启用条，鼠标左键或右键都能打开。报告读取最近一次完成的快照并按已安装模组分组，只显示 Skytility 已经明确识别、但无法通过“设置”“HUD 编辑”“分类”或其组合统一管理的功能；能够正常管理的功能不会显示。检查不会改变提供方数值，也不会给完全未知的未来结构随意编造名称。

## 纯客户端与安全边界

Skytility 在客户端运行，使用已收到的聊天、计分板、Tab、已加载实体、可见菜单与本地输入。它不会自动移动、战斗或钓鱼。开启可选功能前，请了解下方列出的对外操作。

- **Hypixel Mod API** 已随包提供。Hello 与 Location 用于确认会话，入队规则可请求新的 PartyInfo。模组内不包含 Hypixel 应用密钥。
- **地牢玩家快速查看**会将新成员的 Minecraft 名称与可选的楼层信息发往 `api.qcloudy.net`。Shard 规划器也会从该服务请求市场快照。Skytility 不会向该服务发送你的 Minecraft 凭据、聊天记录或模组列表。
- **更新提醒**在 Beta 和 Release 每次启动后首次进入世界时，最多向 `www.qcloudy.net` 查询一次。只有匹配当前游戏版本且更新的正式版才会触发本地提示。Alpha 跳过检查。Skytility 不会自动下载或安装 JAR。
- HTTPS 服务端可看到 IP 地址和模组的 User-Agent。请求与数据保留细节见[隐私说明](https://github.com/northwestcloudy/Skytility/blob/main/docs/PRIVACY_zh_CN.md)。

“被动渲染”不等于“官方批准”。实体轮廓、信标、墙体覆盖和移动预测会让客户端已经收到的信息更容易观察，因此政策风险相对更高。所有 Minecraft 模组均由玩家自行承担使用风险。请阅读最新的 [Hypixel Allowed Modifications](https://support.hypixel.net/hc/en-us/articles/6472550754962-Hypixel-Allowed-Modifications) 与 [Hypixel SkyBlock Rules](https://support.hypixel.net/hc/en-us/articles/4508088842898-Hypixel-SkyBlock-Rules)。

完整表格见[客户端数据流与合规清单](https://github.com/northwestcloudy/Skytility/blob/main/docs/COMPLIANCE_zh_CN.md)。

## 命令与对外操作

| 玩家操作 | 结果 | 发往服务器的内容 |
|---|---|---|
| `/qca`、`/qc`，开发版还支持 `/skytility` | 打开本地设置 | 无 |
| `/qshard [英文搜索内容]` | 打开本地离线 Shard 指南 | 无 |
| `/cake`、`/centurycakeeffect` | 打开本地 Century Cake 计时 | 无 |
| `/qcawolf status` | 查看本地狼 Slayer 状态 | 无 |
| 点击蛋糕续期链接 | 访问指定岛屿 | `visit northwestcloudy` |
| `/th` | 玩家主动触发 Torrhus 快捷命令 | `warp torrhus` |
| `/helia` | 玩家主动触发 Helia 快捷命令 | `chapter torrhus` |
| 点击 **重连** | 对内存中记住的服务器目标发起一次正常连接 | Minecraft 正常连接 |

可选的组队和聊天工具可接受邀请、响应获准成员的请求、切换频道，并向 Minecraft 服务器发送对应指令。坐标指令可在聊天中分享你的位置。`//` 快捷指令由玩家手动输入。开启自动响应前请核对允许的发送者与白名单。

手动踢人需点击资料卡。独立的入队规则仅在明确失败且通过[地牢](#地牢)中的复核后，才可发送一次 `party kick`。终端开关会为符合条件的真实点击发送一次替换后的容器操作。

## 本地保存的数据

游戏实例的 `config` 文件夹会保存以下本地数据。

- `config/qcloudy_addition.json`：语言、功能设置、HUD 外观/位置/缩放、记住的宠物信息、按 Profile 保存的已接收狩猎数据、Fairy Soul 状态，以及 Shard Planner 设置/速度/图位置。
- `config/qcloudy_addition_shard_warehouse.json`：玩家实际打开 Hunting Box 页面后，按本地 Profile 保存的 Shard 数量和观察时间。
- `qcloudy-pet-rejoin.json` 保存一条近期的账号、地牢实例、已确认宠物和时间记录。满十分钟即不再用于恢复。
- `qcloudy_addition_century_cakes.json` 保存已确认的蛋糕计时记录。
- `qcloudy_addition_friends.json` 和 `qcloudy_addition_guild.json` 保存用于核对发送者的本地名单。

旧版 `autumecloudyaddition.json` 只读取一次用于迁移。保存时会先写临时文件，并在系统支持时进行原子替换。

远端地牢资料卡只保存在内存中。Skytility 不保存登录凭据或聊天记录。

## 兼容性与故障排查

### 游戏无法启动

- 按[安装表](#安装)核对 Minecraft 版本、Java 25、Fabric Loader 与 Fabric API。
- 删除重复或旧版 Skytility JAR。
- 不要把 `-sources.jar` 当作可运行模组放入 `mods`。

### HUD 或 HUD 编辑框没有出现

这通常是正常逻辑。只有当功能开启、当前位置/状态已经加载并且确实存在可见行时，HUD 才会渲染并出现在编辑器中。标题或占位符不能让一个空面板继续存在。

### Dwarven 指针没有精确落在某个方块

Dwarven 地图是单层、近似的 X/Z 概览图，明确忽略 Y 和楼层/子区域名称。箭头应该实时、连续移动，但背景本身不是逐方块精确测绘地图。

### Shard 的 Cheapest 规划不可用

Bazaar 报价缺失或过期时，部分价格路线可能不可用。可稍后重试，或先用离线获取速度与 Ironman 模式规划。Skyblocker 为可选模组。

### 外部模组提供者没有出现

在「通用 → 兼容模组」开启对应编辑器并确认刷新。可在「兼容性缺失报告」查看暂不支持的设置。单独打开 Skytility 不会重新扫描。

### 真实物品图标与内置 Shard 图标不同

如果 Skytility 已经收到匹配的真实 ItemStack，会优先让 Minecraft 渲染真实物品，使服务器或材质包表现生效；从未观察过的目录条目使用内置的对应 ID 离线图标。

## 报告 Bug

请创建 [GitHub Issue](https://github.com/northwestcloudy/Skytility/issues)，并提供：

- Skytility 版本和完整文件名
- Minecraft、Fabric Loader、Fabric API 与 Java 版本
- 完整模组列表及版本
- 使用语言和 GUI Scale
- 出现问题的具体岛屿/地点以及复现步骤
- 预期结果与实际结果
- UI/渲染问题的截图或短视频
- `latest.log`；如果崩溃，还需要 Crash Report
- 只安装 Fabric API 与 Skytility 时是否仍然发生

不要上传 Access Token、会话标识、私人聊天或其他敏感信息。

## 验证、许可证与致谢

0.3.13 的两个版本各通过 684 项自动化测试和 27 组隔离客户端测试，包含连续十次模拟结茧复活。尚未在 Hypixel 正式服或完整模组包环境中实测。

自动测试与压缩包检查不能代替真实 Hypixel 回归、所有 GUI Scale、所有材质包和未来每一种模组组合。准确测试边界请查看[当前验证报告](https://github.com/northwestcloudy/Skytility/blob/main/docs/VALIDATION_zh_CN.md)。

项目文档：

- [更新日志](https://github.com/northwestcloudy/Skytility/blob/main/CHANGELOG_zh_CN.md)
- [完整功能定义](https://github.com/northwestcloudy/Skytility/blob/main/docs/FEATURES_zh_CN.md)
- [实现与数据流](https://github.com/northwestcloudy/Skytility/blob/main/docs/IMPLEMENTATION_zh_CN.md)
- [合规清单](https://github.com/northwestcloudy/Skytility/blob/main/docs/COMPLIANCE_zh_CN.md)
- [第三方声明](https://github.com/northwestcloudy/Skytility/blob/main/THIRD_PARTY_NOTICES.md)

Skytility 源代码采用 **GNU Lesser General Public License v3.0 or later（`LGPL-3.0-or-later`）**。经过审核的离线事实/资源及其许可证均记录在 `THIRD_PARTY_NOTICES.md` 中，其中包括 Hypixel SkyBlock Wiki 和 MIT 许可证的 SkyShards 图标数据。运行中的模组不会联系这些来源。
