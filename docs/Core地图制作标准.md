# CESC Core 地图制作标准

[项目首页](../README.md) ｜ [归档范围](归档范围.md)

从《六中拾光》第九版起，新地图和现有地图的新版本默认采用 **CESC Core 作者工程 → `.cescmap` 模板 → 独立实例验收** 的流程。第八版保留为原版纪念存档和对照基线。普通存档如需单独发布，另做不依赖 Core 的兼容版本并独立验收。

## 1　以最新通过验收的 Core 为准

每次制图开工、项目启动游戏和打包前，先核对 [CESC-Core](https://github.com/Project-CESC/CESC-Core) 的版本、验收报告和验收记录。选用最新通过验收的 Core，按同一版本的 README、地图组规范、接口、Schema 和部署说明执行。开发分支的新提交不能单独作为通过验收的依据。遇到差异时以最新通过验收的 Core 文档为准。

核对接入包、Core、Bootstrap 和 SDK 的版本及校验值。若有更新，先用工程副本按新版规范迁移，在独立实例复建内容锁、验证建档与兼容性。缺少配套文件或验收证据时先核实，不混装或覆盖旧实例。已分发的 ZIP 保留发布时的依赖组合，玩家存档继续使用对应环境。

下表及后文中的具体参数、容量和命令属于本次 [P2 验收快照](https://github.com/Project-CESC/CESC-Core/blob/v0.3.0-p2/docs/18-p2-results.md)。[本次地图规范](https://github.com/Project-CESC/CESC-Core/blob/v0.3.0-p2/docs/17-map-standard.md) 随下一次验收更新。

| P2 项目 | 当前基线 |
| --- | --- |
| 游戏 | Minecraft Java 1.20.1，DataVersion 3465，Forge 47.4.32，64 位 Java 17 |
| Core | 0.3.0-p2，内容协议 3。核心、Bootstrap、SDK 同版 |
| 源工程 | 工程根 `profile.json`，`maps/<id>/manifest.json`、`world/`、`content/`、`behaviors/`，共享资源放 `packs/`，世界规则按需放 `dlcs/` |
| 格式 | 游戏配置、profile 与模型用 v1。新地图、素材包清单的 `format_version`、`core_api` 用 2。方块、行为、DLC、锁和报告用 v2。源清单省略 `world_hash` |
| 依据 | Core 的 `docs/17-map-standard.md`、`16-p2.md`、`18-p2-results.md`、`19-p2-preview.md`、`13-v1.md`、`p1-assets.md`、`p2-blocks.md`、`p2-rules.md` 与 `sdk/schema/` |

## 2　先核实原图，再做一个房间

1. 对停机原图、资源包和参考资料留存校验值，在副本上工作。记录坐标朝向、比例、楼层、出生点、对照机位和素材来源。照片、导视与已确认的现场资料优先，推测单列。学校原始影像、标注和授权记录留在本地。
2. 旧图先用接入包内的 `sdk/map_inventory.py` 盘点。按坐标记录原方块完整状态、用途、替换状态和依据。核对同一原版方块在多处的不同用途，保留门、楼梯、红石等必要机制。对无法保留的行为明确登记。
3. 从一间有代表性的房间做起。先完成可步行的路线、一个互动点、同机位前后图及存档重进，再扩至整栋和全图。单人参观地图默认和平、关闭自然刷怪。每张地图单独说明玩法、光照和权限预期。
4. 只从停机副本挑选干净的 `world/`。至少有 `level.dat` 和有效主世界地形。核实实体、地图画、计分板、POI 和其他维度的实际依赖。排除 `Data.Player`、玩家记录、日志、锁、游玩进度、旧 `resources.zip` 和未经审核的可执行内容。禁止只改数据版本号或直接把游玩过的世界回灌模板。

## 3　资产、身份与容量

- 同一地图更新沿用稳定 ID 和命名空间，提升清单版本并更新展示名。新作品分配独立 ID。同一启用组合内每个命名空间只归一处。显式声明跨包的直接依赖，记录署名、许可及再分发范围。待授权内容限组内使用。
- 优先保留合适的原版方块。专属资产归本图，确需多图复用的内容拆入素材包。分别验收画面、碰撞、选区、朝向、物品、开合与发光。P2 行为使用受支持的右键动作，按权限和规则测试。新增能力先查现有接口。
- P2 按**整个启用组合**统计 1,024 个方块 ID 和 4,096 个状态。每个模型最多 64 个元素。单包最多 4,096 个条目，StageMap 输出归档合计最多 192 MiB。另查纹理、解压和资产分项预算。每版登记现用量和余量，合并地图必须重算。

## 4　在新目录构建

以下命令在 P2 地图组接入包的解压根目录下分步运行。先选用 64 位 Java 17，将工程放到 `work`，把 `<id>` 换成实际 ID。准备一个未使用的输出路径，父目录已存在，路径在源目录外。游戏和服务端均应关闭。每步检查退出码，失败就暂停该轮部署，保留诊断。

```powershell
$boot = (Resolve-Path -LiteralPath '.\preview\cesc\bootstrap.jar').Path
java -version
java -cp $boot org.cesc.bootstrap.StageMap --check-world '.\work\maps\<id>\world'
if ($LASTEXITCODE -ne 0) { throw '世界检查失败' }
java -cp $boot org.cesc.bootstrap.StageMap .\work .\trial-01
if ($LASTEXITCODE -ne 0) { throw '打包失败' }
$game = (Resolve-Path -LiteralPath '.\trial-01').Path
Copy-Item -LiteralPath '.\preview\mods' -Destination $game -Recurse
Copy-Item -LiteralPath $boot -Destination (Join-Path $game 'cesc\bootstrap.jar')
java -jar $boot plan --side client --game-dir $game
if ($LASTEXITCODE -ne 0) { throw '规划失败' }
```

核对地图、依赖、DLC、权限、待下载和增删项。`requires_approval=false` 时运行下列命令。若为 `true`，先确认该计划的每个变更及来源，再按 Core 规范用本次 `plan_hash` 执行带 `--approve` 的 prepare，随后 verify。计划变化必须重新审查。

```powershell
java -jar $boot prepare --side client --game-dir $game
if ($LASTEXITCODE -ne 0) { throw '部署失败' }
java -jar $boot verify --side client --game-dir $game
if ($LASTEXITCODE -ne 0) { throw '复验失败' }
```

对最终文件再做一次干净部署复核。多图共存通过同一工程的 profile 选择和声明依赖，重新生成锁。禁止拼接旧锁、混用两版核心或覆盖已有实例。修改内容后完全退出再部署。

## 5　交付前必须能回答的问题

| 检查项 | 要留的证据 |
| --- | --- |
| 能否复建 | 源工程清单、SHA-256、二次构建比对、世界摘要、公共摘要、SDK 校验、plan / prepare / verify 原始报告 |
| 能否启动 | 只含正式依赖的干净客户端启动记录。另用独立测试副本确认地图模板、创建、出生和重进。离线 verify 无法代替游戏实测 |
| 地图是否正确 | 逐格差分、原图同机位、贴图与模型、门窗碰撞、楼梯双向、交互反馈和进度持久化。注明自动测试用了哪些辅助工具及哪些部分仍需目检 |
| 兼容到哪一步 | 区分单人、多图组合、联机、性能和迁移。只声明实际通过的范围。涉及多人时另核对服务端、客户端、世界锁和真实连接 |
| 如何回退 | 保存原图及对应运行环境。已创建世界和模板分开。回退时恢复同一版本的 Core、档案、包、锁及世界副本，不能靠删锁强行重进 |

交付目录分别存放 **作者工程、运行、验收、README、兼容性报告和版本校验**。运行目录只含目标组合需要的 `mods/` 和 `cesc/`，不得混入测试模组、测试存档、账号、缓存或原始素材。游戏中创建的进度留在实例 `saves/` 下。完成解包、逐项校验和复建后再清理一次性交接件。遵守各项许可和[公开范围](归档范围.md)，发布前单独核对 Git 变更。

## 6　整合包版本与发布命名

整合包版本统一为 `0.x.y`。`x` 取已验收的 Core 阶段数字，`y` 取地图的公开版次。Core 自身的版本、地图内部清单版本、地图 ID 和内容协议分别记录，保持各自含义。

| 项目 | 取值规则 | 六中拾光第九版 |
| --- | --- | --- |
| 整合包版本 | `0.<Core 阶段>.<地图版次>` | `0.2.9` |
| Core | 验收记录中的完整版本 | `0.3.0-p2`，阶段 P2 |
| 地图 | 版次独立于内部清单与稳定 ID | 第九版，清单 `0.4.2`，ID `liuzhong_v8` |
| 实例名称 | `CESC-<固定地图代号>-<整合包版本>` | `CESC-Liuzhong-0.2.9` |

外层 `manifest.json` 的 `name` 与实例名一致，`version` 与整合包版本一致。文件名、首页、校验清单同步更新。若 P2 内仅更新 Core 补丁，地图仍为第九版，整合包版本保持 `0.2.9`，用完整 Core 版本、提交和 SHA-256 区分构建。若改为第十版则用 `0.2.10`，若同一第九版改用通过验收的 P3 则用 `0.3.9`。

**默认成品是一个可直接导入启动器的 CurseForge 格式 ZIP。** 每张地图单独发布一个可用版本，包含对应的 Core 运行文件、地图、配置和匹配的内容锁。玩家下载成品 ZIP，无需手动拷贝模组或解压地图。[第九版成品示例](../liuzhong/六中拾光·第九版/发布/README.md)

单图 P2 版本按 [CurseForge 的 ZIP 结构](https://support.curseforge.com/support/solutions/articles/9000198500-exporting-a-modpack-for-curseforge-project-submission) 和 [PCL 导入逻辑](https://github.com/Meloong-Git/PCL/blob/main/Plain%20Craft%20Launcher%202/Modules/Minecraft/ModModpack.vb) 组织。根目录直接放 `manifest.json` 和 `overrides/`。不得多套一层文件夹。

```text
manifest.json
overrides/
├── mods/cesc-core.jar
└── cesc/
    ├── bootstrap.jar
    ├── config.json
    ├── content.lock.json
    ├── maps/<稳定地图ID>.cescmap
    └── profiles/sample.json
```

1. 先核实地图及随包运行文件的发布权限。内部试制件留在本地。许可或逻辑内容发生变更时递增地图清单版本，修改清单后用正式工具重建并生成新锁。保留旧实例和对应存档。
2. 外层清单使用 `manifestType=minecraftModpack`、`manifestVersion=1`、`overrides=overrides`，锁定 Minecraft 版本及首选加载器，如 `forge-47.4.32`。清单名称采用便于区分的实例名，包含项目、地图和版本。完整内置运行文件并无额外下载项时，`files` 为空数组。不得夹带游戏本体、登录数据、启动器命令、调试模组或已有游玩记录。
3. 默认文件名为 `CESC-<固定地图代号>-<整合包版本>-MC<游戏版本>-Forge<加载器版本>.zip`。若使用多地图、共享素材包、DLC 或其他加载器，按目标档案重新部署并单独审核依赖清单。不得把其他实例的文件直接并入 ZIP。
4. 在新的空目录按导入语义还原 `overrides`，检查文件清单、JAR 版本、SHA-256、地图摘要、依赖与锁，运行 plan 和 verify。记录启动器导入及游戏内验收的实际范围，尚未执行的步骤明确注明。保留本地测试证据。
5. 提交时只放成品 ZIP、说明及校验文件。首页直接链接 ZIP，写明首次导入、建档、重进、旧版隔离和回退方式。推送后核对远端提交与下载文件的 SHA-256，避免把仓库源码 ZIP 当作成品分发。
