# 狂怒（FURY）

> 基于 Unreal Engine 5.8 的月球基地单人第一人称射击游戏 —— 实时渲染与程序化内容生成实践

![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-5.8-0E1128?logo=unrealengine&logoColor=white)
![C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Win64%20%7C%20DX12-2C2C2C)
![Course](https://img.shields.io/badge/Computer%20Graphics-Final%20Project-C0392B)
[![Release](https://img.shields.io/badge/Release-v1.0%20%C2%B7%20Win64-2EA043?logo=github&logoColor=white)](https://github.com/wxr1518/SDUCG_2026_FinalProject_WREX/releases/tag/v1.0)

《狂怒》是计算机图形学课程的大作业：用 Unreal Engine 5.8 和 C++ 做的单人 FPS，舞台是一座建在月球上的基地。玩法向 DOOM、英雄萨姆那一类快节奏射击靠拢——不铺剧情、单线推进，把大部分时间花在画面上。除了角色和枪械动画用的是现成素材，程序化天空、月面材质、四倍地形、火箭模型提取和战斗特效都是本项目自己做的。

> **下载试玩**：[狂怒 v1.0 · Win64 Shipping（约 663 MB）](https://github.com/wxr1518/SDUCG_2026_FinalProject_WREX/releases/tag/v1.0) —— 解压后双击 `newmoon.exe` 即可运行，无需安装 Unreal Engine。

| 实机截图 | |
|---|---|
| ![月面全景（主菜单背景）](docs/screenshots/01_menu.jpg) | ![双枪 AK 与怪群](docs/screenshots/02_dual_ak.jpg) |
| 月面全景：木星、星空与基地轨道站 | 双枪 AK 清怪，远处是基地建筑 |
| ![程序化天空](docs/screenshots/03_sky.jpg) | ![月面材质近景](docs/screenshots/04_lunar_surface.jpg) |
| 程序化天空：星点、星云与太阳光晕 | 月面砾石与土壤过渡、地面掉落物 |
| ![坦克视角的 4 倍地形](docs/screenshots/05_terrain_tank.jpg) | ![六管 AK 实战](docs/screenshots/06_hex_ak.jpg) |
| 坦克视角：四倍地形远景与怪群 | 六管 AK 实战：枪口焰与敌方激光 |

## 玩法与流程

整局游戏由任务导演 `ADoomQuestDirector` 的 16 状态状态机推进，单线一条路走完：

1. 主菜单点「开始游戏」，空手降落在月球基地；
2. **集装箱 1**：靠近触发语音与字幕，拿到第一把 AK（单枪）——*存档点 1*；
3. **集装箱 3**：途中清理遭遇的 Whisper，拿到第二把 AK，解锁双枪（按 `2` 切换）——*存档点 2*；
4. **兵营机库**：语音播完后靠近 Leopard 2A7 坦克按 `E` 驾驶——*存档点 3*；
5. **集装箱 4**：升级为六管 AK（按 `3` 切换）——*存档点 4*；
6. **火箭发射台**：重启火箭并坚守 180 秒，撑过去进入占位过场，随后回到主菜单。

| 内容 | 说明 |
|---|---|
| 武器 | 单枪 / 双枪 / 六管 AK 三种持枪形态，按 `1` `2` `3` 切换（需先解锁） |
| 六管 AK | 六把枪呈环形阵列，一次齐射打出 6 条弹道、只消耗 1 发弹药；形态参数全部暴露在蓝图里可实时调，见 [六管 AK 可调参数](六管AK可调参数.md) |
| 载具 | Leopard 2A7：左键机枪（5 伤害/发）、右键主炮（直击 100，7 m 范围伤害最低衰减到 35%），车体撞怪也有兜底伤害；`F` 上车、`E` 下车 |
| 敌人 | **Whisper**：近身扑击的近战杂兵（20 血，每次抓 5 血）；**Numen 无人机**：悬停射击，被打死后原地自爆（5 m 内 20 伤害，不分敌我） |
| 反馈 | 血条、准心、受击 / 回血 HUD 闪色、击杀布娃娃、掉落物（血包 / 弹药箱）、字幕与任务提示 |
| 音频 | 主菜单循环曲 + 5 首战斗曲（300 m 内有敌人才渐入，一首播完还有怪就换下一首）、剧情语音、枪声与怪物音效 |
| 界面 | Slate 主菜单（开局暂停）、死亡界面（「上个存档点」/「返回主菜单」）、HUD、字幕、任务提示、3 秒占位过场 |

> 存档目前只保存在进程内存里，退出游戏即清空。

### 操作键位

| 操作 | 按键 |
|---|---|
| 移动 / 视角 | `W` `A` `S` `D` + 鼠标 |
| 跳跃 | `空格` |
| 开火 / 坦克机枪 | 鼠标左键 |
| 瞄准 / 坦克主炮 | 鼠标右键 |
| 换弹 | `R` |
| 切换持枪形态 | `1` 单枪、`2` 双枪、`3` 六管 |
| 互动 / 升级武器 / 上坦克 | `F` |
| 离开坦克 | `E` |
| 暂停 / 主菜单 | `Esc` |

## 图形与工程实现

按一帧画面从几何到屏幕的顺序，各部分的做法和关键数据：

**几何**

- **四倍地形**：把原地形高度图用三角波折叠镜像拼成 5482² 的新高度图，每格 150 cm，整体 8.22 km 见方、约 3000 万顶点；距边界 450 m 内用 smoothstep 渐入新地貌并叠加随距离增大的域扭曲，避免看出「四块互相镜像」。跨边界逐行采样高差的平均值不超过 7.2 cm、最大值不超过 12.9 cm。
- **火箭模型提取**：从一段 23 m 见方的航拍扫描（10 个 mesh 分块、8192 贴图）里筛出火箭本体——地面法线拟合 → 按高度给半径阈值的圆柱裁剪 → 只保留中性色去掉树和地表 → 立直落地；得到 1148 个三角形、4.2 × 4.2 × 23.3 m 的模型，保留原 UV 与贴图。

**材质**

- **程序化天空 `M_SpaceSky`**：半径 7.5 km 的球面网格 + 自写 Unlit 材质，不看任何全景贴图，每个像素只按视线方向计算：三维格点哈希生成星点（密度 90，避开经纬极点拉伸与立方体分面接缝）、太阳圆盘与 `exp` 光晕、7 块局部星云加 1 层银河背景用 gnomonic 切平面投影配圆形噪声遮罩采样。星云位置、大小、亮度等 30 多个参数全部收进材质实例 `MI_SpaceSky`。相机平移 15 万 cm 前后的截图像素平均差 0.004（0–255 标度）。
- **月面材质**：砾石与土壤两套 PBR 贴图各 4 张（BaseColor / Normal / Roughness / AO，共 8 张），两种平铺尺度（周期约 14.3 m 与 4.8 m），用 HLSL Custom 节点给两层 UV 分别加随机旋转和偏移；混合遮罩是 3 个八度的 fbm 加域扭曲，四个通道全部按遮罩插值，法线用 `normalize(lerp(NA, NB, α))`。

**光照与后处理**

- 删掉 `SkyAtmosphere` 后改为固定曝光（brightness 1.5，实测曝光倍率约 0.707），方向光仰角 28°，天空材质里的太阳方向与方向光手动同步，木星相位按背阳侧计算。
- 运动模糊从引擎默认 0.5 / 5.0 调到 0.10 / 0.8，解决移动时星点被拖成几十像素长线的问题。
- `r.ScreenPercentage=80` 配合 TSR 上采样，关闭 Lumen 反射改走 SSR + 反射捕获，45 m 外的敌人关闭动态阴影。

**特效**

- Niagara 枪口焰（六管时在 6 个枪口 socket 上轮转）、曳光（先沿准星打 `ECC_Visibility` 射线求命中点，再让粒子以 60000 cm/s 飞到命中点停留 0.06 s，保证看到的弹道终点与伤害射线一致）、命中火花与弹孔贴花。
- 激光与遭遇战光圈用动态材质实例改颜色和自发光；敌人受击整体缩放 1.10 倍再回落。

**物理与碰撞**

- 扫描网格自动生成的凸包会把机库、飞船和集装箱这类凹空间填实，改为清除简单凸包 + `UseComplexAsSimple` + 双面几何，并用批量射线复测整条路线。
- Whisper 死亡切布娃娃后显式忽略 `Vehicle` 与 `PhysicsBody` 通道，避免解穿透冲量把坦克顶得旋转离地。
- 坦克炮弹一帧能飞约 8 m，改为按预测 0.1 s 弹道位置计算敌人到运动线段的最近距离作为接近判定，再补一条遮挡射线防止隔墙命中。

**界面与系统**

- `Slate` 写的全屏主菜单与死亡界面（不依赖 UMG 资产）、`AHUD` 绘制的血条 / 准心 / 任务提示与字幕队列。
- 战斗音乐切歌先把音量压到 3% 再 `Play()` 后逐帧淡入（直接 0 音量起播会被引擎立即停掉）。

## 项目结构

```
newmoon/
├─ Source/newmoon/          C++ 玩法与界面代码（约 20 个模块）
├─ Content/                 关卡、材质、贴图、动画、音频等资产
│  ├─ lunar/                主关卡 /Game/lunar/maps/lunar 及月面材质、地形
│  ├─ Whisper/              Whisper 的网格、动画与音效
│  ├─ Blueprints/           玩家、GameMode、GameMode 与 BP_DoomGrunt 等蓝图
│  └─ EvolveStudio/         坦克载具（Leopard 2A7）与特效
├─ Plugins/                 工程插件（FPSAnimationPack 第一人称动画、UE_MCP_Bridge 编辑器工具）
├─ Config/                  工程与打包配置
├─ docs/screenshots/        README 用实机截图
└─ 六管AK可调参数.md        六管 AK 的蓝图参数说明
```

主要源码文件：

| 文件 | 职责 |
|---|---|
| `FirstPersonSoldierCharacter.h/.cpp` | 第一人称移动与视角、三种持枪形态、射击换弹瞄准、上下坦克、受击反馈 |
| `DoomQuestDirector.h/.cpp` | 16 状态任务状态机、语音字幕、分波刷怪、存档点、战斗音乐切换 |
| `DoomCheckpoint.h/.cpp` | 存档数据结构与进程内存储 |
| `DoomMainMenu` / `DoomDeathScreen` / `DoomCutscene` | Slate 主菜单、死亡二选一、占位过场 |
| `DoomHUD` / `DoomSubtitle` / `DoomQuestOverlay` | HUD 绘制、字幕队列、任务提示 |
| `DoomGrunt` / `NumenDrone` / `NumenLaser` | 近战敌人与死亡布娃娃、无人机悬停与自爆、激光生命周期 |
| `DoomEncounter` / `DoomSpawner` / `DoomPickup` / `DoomTankInteract` / `DoomDamageRules` | 遭遇战触发、刷怪队列、掉落物、载具交互、伤害口径统一 |
| `HeadBobComponent` / `HeadBobCameraModifier` | 走路与落地的镜头晃动 |

## 构建与运行

### 环境要求

- Windows 10 / 11 x64，独立显卡支持 DirectX 12（SM6）
- Unreal Engine **5.8**（Epic Games Launcher 安装）
- Visual Studio 2022（MSVC v143 + Windows SDK）

### 在编辑器中运行

1. 双击 `newmoon.uproject`，提示缺少模块时选「是」编译，或先在命令行构建；
2. 启动后默认打开关卡 `/Game/lunar/maps/lunar`；
3. 点 Play（PIE），出现主菜单后选「开始游戏」。

修改 C++ 后可以直接在编辑器里用 Live Coding 热重载，也可以关掉编辑器后完整构建：

```bat
"C:\Program Files\Epic Games\UE_5.8\Engine\Build\BatchFiles\Build.bat" newmoonEditor Win64 Development -Project="C:/unreal/newmoon/newmoon.uproject" -WaitMutex
```

### 打包 Shipping 版

打包配置写在 `Config/DefaultGame.ini` 的 `[/Script/UnrealEd.ProjectPackagingSettings]` 里：只烘焙主地图 `/Game/lunar/maps/lunar`，`DirectoriesToAlwaysCook` 白名单列出 C++ 里按路径加载、蓝图又不引用的目录（`Audio/*`、`Blueprints`、`FX`、`UI/MainMenu`、`Whisper`、`enemy`），`DirectoriesToNeverCook` 排除未使用的演示地图和 `enemy/Cyborg_*`；输出为 IoStore + Pak、Oodle Kraken 压缩。

```bat
"C:\Program Files\Epic Games\UE_5.8\Engine\Build\BatchFiles\RunUAT.bat" BuildCookRun ^
  -project="C:/unreal/newmoon/newmoon.uproject" -noP4 -platform=Win64 -clientconfig=Shipping ^
  -targetplatform=Win64 -build -cook -stage -pak -iostore -compressed -nodebuginfo ^
  -utf8output -nocompileeditor -skipbuildeditor -archive ^
  -archivedirectory="C:/unreal/newmoon/Saved/Archive_Shipping"
```

- 当前结果：归档 786 MB（zip 约 663 MB），入包的游戏资产 764 个（源 Content 约 7 GB、3826 个）；`Config/DefaultDeviceProfiles.ini` 把地形、角色、武器等纹理组的 `MaxLODSize` 封顶 2048，`Content/UI` 不缩。
- 打包版**只烘焙 DX12 SM6 着色器**（约省 18 MB），因此需要支持 DX12 的显卡；老显卡可把 `Config/DefaultEngine.ini` 里的 `+D3D11TargetedShaderFormats=PCD3D_SM5` 恢复回来重新打包。
- 注意：`BP_DoomGrunt` 必须整目录列入 `AlwaysCook`。Whisper 的网格挂在蓝图 `BP_DoomGrunt` 上，C++ 里 `LoadClass` 失败会退化成没有网格的基类——怪能打你，但你看不见它。在 Git Bash 里调用 UAT 时不要传 `-map=/Game/...`，路径会被转换成 `PortableGit/Game/...`。

### 仓库说明

本仓库是**打包发布仓库**：只放项目说明与实机截图，源码、Content 资产和打包产物都不进 git。

- **可玩版本**：`狂怒_Win64_Shipping.zip`（约 663 MB，解压后得到 `狂怒_Win64_Shipping/`）挂在 [Releases](https://github.com/wxr1518/SDUCG_2026_FinalProject_WREX/releases/tag/v1.0) 页，解压后双击 `newmoon.exe` 直接运行，无需安装 Unreal Engine。
- **打包产物不进 git**：`Engine/`、`newmoon/`、`newmoon.exe`、`Manifest_*.txt` 合计 663 MiB，已由 `.gitignore` 排除。其中 `newmoon-Windows.ucas`（580 MiB）和 `newmoon-Win64-Shipping.exe`（161 MiB）超过 GitHub 单文件 100 MB 的硬限制，直接提交会被服务端 hook 拒收。
- **源码另行存放**：源码工程跟踪约 3.7 GB 素材（`Content/lunar/maps/lunar.umap` 单个约 220 MB），`Content/Fab/` 与 `Content/enemy/`（约 300 MB）也没入库，不适合放在本仓库。

## 已知不足与后续计划

- **存档未落盘**：只存在进程内存，退出即清空；过场动画是 3 秒占位画面。
- **星云不是纯程序化**：7 块星云和银河来自真实天文照片，材质只做投影、遮罩、压高光和降饱和。
- **地形离线生成**：高度图由 Python 脚本算好后导入，换图需要重跑脚本，不是运行时 / GPU 生成。
- **缺逐项性能数据**：只记录了改过哪些 cvar 和降低了哪些更新频率，没有逐项 Profiler 帧时间。
- 后续优先：用 Unreal Insights / Stat GPU 采集各环节帧时间；做 TAA / TSR 下移动星点的连续帧对比；把地形拼接和火箭筛选脚本整理成参数外置的小工具。

## 成员与致谢

| 成员 | 分工 |
|---|---|
| 王叙然 | 程序与图形：任务流程与战斗系统 C++；程序化天空与月面材质；四倍地形与火箭网格筛选；光照曝光与性能取舍 |
| 刘卫群 | 关卡与演示：关卡搭建与路线整理；碰撞体清理与射线复测；实机截图与演示视频；报告与答辩 PPT 整理 |

素材来源：

- 引擎与模板：Unreal Engine 5.8、FPS Animation Pack（枪械第一人称动画，位于 `Plugins/FPSAnimationPack`）；
- 第三方素材包：Fab 商城素材（Leopard 2A7 坦克载具、火箭所在的航拍扫描场景、部分贴图与特效）、Whisper 敌人角色包、Numen 无人机包、音效与音乐（各资产原始文件名保留在 `Content/` 中）；
- 自制部分：`Source/newmoon` 全部 C++ 代码、`M_SpaceSky` 与 `MI_SpaceSky`、月面材质、四倍地形与火箭提取流程、关卡灯光与后处理参数。

第三方素材版权归原作者所有，本项目仅用于课程学习与展示，不用于商业分发。参考书目：Akenine-Möller 等《Real-Time Rendering》第 4 版，Epic Games UE 5 官方文档。
