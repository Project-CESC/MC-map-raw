# 六中拾光 · 第九版 · 课间十分钟

**[下载 0.2.9 整合包 ZIP](https://raw.githubusercontent.com/Project-CESC/MC-map-raw/main/liuzhong/%E5%85%AD%E4%B8%AD%E6%8B%BE%E5%85%89%C2%B7%E7%AC%AC%E4%B9%9D%E7%89%88/%E5%8F%91%E5%B8%83/CESC-Liuzhong-0.2.9-MC1.20.1-Forge47.4.32.zip)**　·　[文件校验](版本与校验.json)　·　[返回项目首页](../../../README.md)

整合包 **0.2.9**　|　Minecraft Java 1.20.1　|　Forge 47.4.32　|　64 位 Java 17　|　CESC Core 0.3.0-p2

地图采用和平难度和创造模式。整合包里已经放好 CESC Core、Bootstrap、地图模板、配置和匹配的内容锁。无需另装演示包或第八版材质包。

## 用 PCL 安装

1. 点击上面的下载链接，保留 **`CESC-Liuzhong-0.2.9-MC1.20.1-Forge47.4.32.zip`** 的 ZIP 格式。请勿解压，也不要下载 GitHub 的整个仓库 ZIP。
2. 打开 PCL，将下载的 ZIP 拖到启动器窗口中，按提示新建独立实例。也可在启动器的整合包导入入口选择该文件。实例建议保留名称 `CESC-Liuzhong-0.2.9`。如果已有同名实例，另选新名称。
3. 选择 64 位 Java 17，等待启动器补齐 Minecraft、Forge 与运行库，再启动新实例。首次安装可能需要联网。ZIP 不含启动器、游戏客户端、Java 或账号。
4. 第一次进入请选择 **单人游戏 → 创建新的世界 → 地图模板 → 六中拾光 · 第九版 · 课间十分钟 → 从模板创建世界**。以后直接从该实例的单人游戏列表重进。

想体验交互，可在样板教室空手右键吊灯，稍等片刻再右键讲台旁的《课间手记》。再点一次即可还原。

## 版本和存档

- 启动器显示整合包版本 **0.2.9**。其中 2 对应 [Core P2](https://github.com/Project-CESC/CESC-Core/blob/v0.3.0-p2/docs/18-p2-results.md)，9 表示地图第九版。游戏内模板页显示地图清单版本 **0.4.2**。`liuzhong_v8` 是沿用的地图 ID，文件名里的数字不代表展示版次。
- 第九版依赖 Core。`.cescmap` 由 Core 读取，不能直接放进 `saves`。若看不到地图模板，先检查当前实例和 `mods/cesc-core.jar`、`cesc/maps/liuzhong_v8.cescmap` 是否配套。
- 本次统一了 ZIP 文件名、实例名和整合包版本。与此前发布的第九版相比，Core、地图、配置和内容锁均未变化。已经导入该公开版的玩家可以继续用原实例，无需重新建档。其他历史存档请保留对应实例和内容锁。只想使用原版单人存档，可选[第八版](../../六中拾光·第八版/README.md)。
- 当前为单人参观版。部分装饰件有省略面或静态连接，拆墙后可能露空。斜角家具采用分段近似，电梯及部分设备仅作陈设。

## 检查下载

文件应为 **4,333,132 字节**。在下载目录中用 PowerShell 执行下列命令，结果应与 [SHA256SUMS.txt](SHA256SUMS.txt) 一致。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\CESC-Liuzhong-0.2.9-MC1.20.1-Forge47.4.32.zip'
```

发布前已将 ZIP 的 `overrides/` 还原到空目录，逐项核对六个文件，并通过 Core 的 plan 和 verify。此项检查不包含启动器界面导入或玩家实机验收。

本地图成品由 Project CESC 获准发布。CESC Core 与各项素材的权利归原权利人所有。
