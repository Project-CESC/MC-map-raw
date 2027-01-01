# MC-map-raw

> Early attempts, a valuable failure.

Project CESC 的 Minecraft 校园纪念地图与影像记录。

## 六中拾光 · 第九版

**[下载第九版整合包 ZIP](https://raw.githubusercontent.com/Project-CESC/MC-map-raw/main/liuzhong/%E5%85%AD%E4%B8%AD%E6%8B%BE%E5%85%89%C2%B7%E7%AC%AC%E4%B9%9D%E7%89%88/%E5%8F%91%E5%B8%83/CESC-Album9-0.4.2-MC1.20.1-Forge47.4.32.zip)**　·　[安装与存档说明](liuzhong/六中拾光·第九版/发布/README.md)　·　[SHA-256](liuzhong/六中拾光·第九版/发布/SHA256SUMS.txt)

**第九版 0.4.2** 已包含 CESC Core 0.3.0-p2 和校园地图。使用 Minecraft Java 1.20.1、Forge 47.4.32 与 64 位 Java 17。

1. 下载上面的 ZIP，**不用解压**，直接拖进 PCL，按提示安装到新实例。请勿使用 GitHub 的整仓 ZIP。
2. 启动 `CESC-Album9-0.4.2`，选择 **单人游戏 → 创建新的世界 → 地图模板 → 六中拾光 · 第九版 · 课间十分钟 → 从模板创建世界**。
3. 以后从同一实例的存档列表进入。第九版依赖 Core，请保留原实例及内容锁。进入样板教室后可以空手右键吊灯和《课间手记》。

从第九版起，项目按 [CESC Core 地图制作标准](docs/Core地图制作标准.md) 构建，并默认发布可导入启动器的整合包 ZIP。

## 第八版 · 普通单人存档

**[下载六中拾光 · 第八版 ZIP](https://raw.githubusercontent.com/Project-CESC/MC-map-raw/main/liuzhong/%E5%85%AD%E4%B8%AD%E6%8B%BE%E5%85%89%C2%B7%E7%AC%AC%E5%85%AB%E7%89%88/%E5%85%AD%E4%B8%AD%E6%8B%BE%E5%85%89-%E7%AC%AC%E5%85%AB%E7%89%88-Java1.20.1.zip)**　·　[查看存档目录](liuzhong/六中拾光·第八版/WuhanVI_Album8)　·　[浏览第八版相册](liuzhong/六中拾光·第八版/README.md)

![六中拾光 · 主教学楼的蓝色课桌与折面教室](liuzhong/六中拾光·第八版/预览/H8_WIDE.jpg)

第八版《课间十分钟》重做了教室、实验室、宿舍和公共空间的陈设。打开存档后即可在和平难度下用创造模式参观。桌椅、仪器和电梯主要用于展示。

## 将第八版六中地图导入本地

请使用 **Minecraft Java 版 1.20.1**。本项目使用 **Forge 47.4.32 和 64 位 Java 17**，地图无需额外模组。下面的 ZIP 是单人世界存档，基岩版无法直接打开。

### 1. 取出世界文件夹

- **只想玩地图**　点击上方下载链接，解压 `六中拾光-第八版-Java1.20.1.zip`，取出完整的 `WuhanVI_Album8` 文件夹。若链接无法直接下载，可打开 [GitHub 上的存档文件](liuzhong/六中拾光·第八版/六中拾光-第八版-Java1.20.1.zip)，点击下载原始文件。
- **已经下载或克隆整个仓库**　从 `liuzhong/六中拾光·第八版/` 直接复制 `WuhanVI_Album8`。如果下载的是 `MC-map-raw-main.zip`，先解压整包，进入同一路径取出世界文件夹。两种方法任选一种。

### 2. 找到当前实例的 saves

先退出正在游玩的世界。新实例可以先启动一次，进入主菜单后退出。在启动器中选择准备游玩的版本，打开这个版本的游戏目录，再打开 `saves` 文件夹。没有时可以在该目录下新建 `saves`。

| 使用方式 | 如何定位存档目录 |
| --- | --- |
| PCL 等启动器开启版本隔离 | 从所选实例的版本设置打开游戏目录。常见位置为 `.minecraft\versions\<实例名>\saves` |
| Windows 默认游戏目录，未启用版本隔离 | 按 `Win + R`，输入 `%APPDATA%\.minecraft\saves`，按回车 |
| 其他启动器或自定义路径 | 找到当前实例实际使用的游戏目录，在其中打开 `saves` |

### 3. 复制并检查层级

把 **整个 `WuhanVI_Album8` 文件夹** 复制进 `saves`。已有同名世界时，先给新副本改名，例如 `WuhanVI_Album8_copy`，以免覆盖自己的进度。

```text
saves/
└── WuhanVI_Album8/
    ├── level.dat
    ├── icon.png
    ├── resources.zip
    └── region/
        ├── r.-1.-1.mca
        ├── r.-1.0.mca
        ├── r.0.-1.mca
        └── r.0.0.mca
```

打开世界文件夹就应看到 `level.dat`。保留 `resources.zip` 的文件名和压缩状态，它是这张地图的专用材质包。

### 4. 进入游戏

启动刚才选定的实例，进入「单人游戏」，选择 **六中拾光 · 第八版 · 课间十分钟**。导入前已经停在列表页时，先回主菜单再进入。

| 遇到的问题 | 优先检查 |
| --- | --- |
| 世界没有出现 | 核对实例目录和 `level.dat` 的位置。若有两层 `WuhanVI_Album8`，把直接包含 `level.dat` 的内层移到 `saves` 下 |
| 跑道、墙面或标识颜色异常 | 检查 `resources.zip` 是否和 `level.dat` 同级。暂时关闭冲突的全局材质包后重新进入 |
| 提示存档版本不兼容 | 确认启动的是 Java 版 1.20.1。需要尝试其他版本时请使用副本 |

## 上智 · 黄石路老校区

上智以同学的原作为基础，完整存档含原有玩家记录，仅保留在本地。这里可浏览三组图文记录，**没有可下载的上智存档**。相册 HTML 下载后可在浏览器里离线打开。

[春日纪念版](shangzhi/上智校园纪念版/读我.md)　·　[老校区本色版](shangzhi/上智校园本色版/改动与依据.md)　·　[红棕墙面试色](shangzhi/上智墙面试色/红棕版说明.md)

![上智老校区红棕墙面试色](shangzhi/上智墙面试色/照片/02-clay.jpg)

## 资料

[项目记录](docs/项目记录.md)　·　[存档校验](docs/存档校验.md)　·　[版本说明](liuzhong/六中拾光·整合包基线/开发基线.md)　·　[归档范围](docs/归档范围.md)

地图按公开影像与校友回忆近似搭建。上方第八版预览图来自方块模型的离线渲染，游戏内光照可能有所不同。
