# 守灯人 · Tiny Room Shooter

[![Unity](https://img.shields.io/badge/Engine-Unity%206.3%20LTS%20%2F%20%E5%9B%A2%E7%BB%93%E5%BC%95%E6%93%8E-000000?logo=unity)](https://unity.com/)
[![Language](https://img.shields.io/badge/Language-C%23-239120?logo=csharp)](https://learn.microsoft.com/dotnet/csharp/)
[![Build](https://img.shields.io/badge/WebGL%20Build-4.5%20MB-blue)](https://github.com/wybzdwjsm/tiny-room-shooter/releases/tag/v2.9)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

一款使用 Unity / 团结引擎开发的 **2D 平台 Roguelite 弹幕射击游戏**，支持浏览器 WebGL 直接游玩。单局 3～5 分钟，包含 **4 夜主线关卡 + 无尽模式**、**20+ 数据驱动词条（含风险-收益取舍）**、**4 种 Boss 共 22 套弹幕协程招式**，以及 **全程序化美术与音频**（WebGL 构建体积仅 4.5 MB）。

- **源码仓库**：[wybzdwjsm/tiny-room-shooter](https://github.com/wybzdwjsm/tiny-room-shooter)
- **WebGL 可玩包**：[Release v2.9](https://github.com/wybzdwjsm/tiny-room-shooter/releases/tag/v2.9)
- **技术复盘与开发日志**：[POSTMORTEM.md](./Docs/POSTMORTEM.md) · [DEVLOG.md](./Docs/DEVLOG.md)

---

## 一、快速试玩与操作

| 按键 | 功能 | 说明 |
| --- | --- | --- |
| `A` / `D` | 左右移动 | 地面/空中独立加减速与摩擦力 |
| `Space` | 跳跃 | 支持土狼时间（0.12s）、跳跃缓冲（0.12s）与松键变高 |
| `Shift` / 鼠标右键 | **无敌冲刺（Dash）** | 0.14s 水平高速位移 + 0.18s 无敌帧，用于穿越弹幕墙与酸雨 |
| `J` / 鼠标左键 | 瞄准射击 | 鼠标指向瞄准，支持高射速与多弹丸散射 |
| `1` / `2` / `3` | 波间三选一词条 | 数据驱动构筑流派（高射速 / 重炮 / 机动 / 体质流） |
| `Esc` / `M` | 暂停 / 静音 | 全程 `Time.timeScale == 1` 门控暂停 |
| `Ctrl + F9` | 调试跳波 | 开发与测试专用 |

> 建议在仓库中补充一张 `Docs/media/gameplay.gif` 实机演示动图并嵌入此处，可显著提升 GitHub 主页与简历展示效果。

---

## 二、系统架构概览

```mermaid
flowchart TB
    Input[InputReader
输入采集 -100] --> Motor[PlayerMotor
非对称重力 / 冲刺 / 落地检测]
    Input --> Weapon[Weapon
96发环形对象池 / 零GC射击]
    Motor --> PVis[PlayerVisual
视觉与物理分层]
    Motor --> Health[PlayerHealth
血量 / 无敌帧 / 越界保护]

    Run[RunManager
关卡状态机 / 波次 / 确定性RNG / 死锁保险] --> Mod[Modifier & RunStats
值类型数值 / 数据驱动词条]
    Run --> Enemy[Enemy
Charger / Turret / Shooter]
    Run --> Boss[Boss
6状态机 + 22协程招式 + 4发射原语]

    Weapon --> Feedback[HitFeedback & FxRings
三级震屏预算 / 粒子]
    Health --> Feedback
    Boss --> Audio[GameAudio & MusicSynth
程序化音效与BGM]
    Art[ArtStore & Backdrop
逐像素程序化贴图] -.-> Boss
    Art -.-> PVis
```

---

## 三、核心工程亮点（面向技术评审）

| 领域 | 实现方案 | 解决的实际工程问题 |
| --- | --- | --- |
| **动作手感** | 非对称重力（下坠 ×1.15）+ 土狼时间 0.12s + 跳跃缓冲 0.12s + 松键截断 + 无敌冲刺 Dash | 消除“月球飘”、离台按跳失效、落地前吞键；提供穿越弹幕的主动博弈手段 |
| **确定性随机** | 全局单一 `System.Random(seed)`，禁止混用 `UnityEngine.Random` | 同 Seed 下地图平台、刷怪、词条与 Boss 落点 100% 可复现，便于复盘与排障 |
| **数据驱动 Roguelite** | `RunStats` 使用 C# `struct` 值类型；`Modifier` 纯数据描述 + 单一 `switch` 映射 | 重开一局零状态污染；新增词条零战斗逻辑侵入 |
| **零 GC 子弹对象池** | `Weapon` 预分配 96 发子弹池 + 环形游标复用，命中仅 `SetActive(false)` | 满 Build 高射速多弹丸下不丢弹、运行时零 GC Alloc 尖峰 |
| **Boss 协程状态机** | 6 基础状态 + 22 独立招式协程 + 4 发射原语（扇形/环形/天降/单发）+ `attackSerial` 代数校验 | 加招不改状态机；Boss 死亡/重开时旧协程自动失效，杜绝“死后发弹” |
| **无 timeScale 暂停** | 全项目 `Time.timeScale` 恒为 1，各系统统一门控 + 四道死锁保险 | 规避编辑器暂停冲突与顿帧未还原导致的永久慢动作 Bug |
| **分层打击反馈** | Hit / Kill / Hurt 三级震屏预算 + 0.05s 窗口取 Max + 二次衰减 + 玩家可调强度 | 防止高频命中淹没低频击杀反馈，拒绝画面抖动眩晕 |
| **极致包体控制** | 角色/Boss 贴图、粒子、BGM、音效全运行时代码生成 | 无外部素材依赖，WebGL 成品仅 **4.5 MB** |

---

## 四、目录结构

```text
tiny-room-shooter/
├── .github/workflows/ci.yml   # 仓库规范自动检查（.meta 配对、大文件校验等）
├── Assets/
│   ├── Scripts/               # 核心 C# 脚本（玩家、武器、敌人、Boss、Roguelite、程序化音画）
│   ├── Scenes/                # StarterScene / W2 / W3 / W4
│   ├── Data/                  # PlayerStats ScriptableObject 参数资产
│   ├── Editor/                # BuildHelper（WebGL 打包）、SceneHealth（缺失脚本诊断）
│   └── Resources/Art/         # 基础美术资源
├── Docs/                      # DEVLOG / POSTMORTEM / PLAYTEST-NOTES / RELEASE-CHECKLIST / ITCH-PAGE
├── serve-webgl.js             # 本地 WebGL 预览静态服务（正确设置 wasm MIME）
├── .editorconfig              # 统一代码风格与 UTF-8 编码规范
├── CONTRIBUTING.md            # 开发、分支与 Commit 规范
└── LICENSE                    # MIT 开源协议
```

---

## 五、本地运行与打包

1. **Unity 编辑器运行**
   - 使用 **Unity 6.3 LTS** 或 **团结引擎** 打开项目。
   - 打开 `Assets/Scenes/StarterScene.unity`，点击 Play。
   - 若输入无响应，请在 `Project Settings → Player → Active Input Handling` 中设置为 `Both`。
2. **WebGL 打包**
   - 菜单栏执行 `Tools → Build WebGL (for itch.io)`，产物输出至 `Builds/WebGL`。
   - `BuildHelper` 会自动检测 `EditorApplication.isCompiling`，避免编译期间误打包。
3. **本地预览 WebGL**
   ```bash
   node serve-webgl.js "Builds/WebGL" 8788
   ```
   浏览器访问 `http://localhost:8788`（请勿直接用 `file://` 打开，否则浏览器会拦截 `.wasm` 加载）。

---

## 六、后续演进路线（Roadmap）

- [ ] **架构拆分**：将 `RunManager.cs`（1450+ 行）拆分为 `WaveDirector`、`ArenaBuilder`、`RunHud`、`RunStateMachine` 四个独立模块，并按功能目录组织脚本与 `.asmdef`。
- [ ] **玩法深化**：新增连击倍率（Combo）系统、暴击反馈与更多冲刺联动词条（如冲刺留雷 / 冲刺换弹）。
- [ ] **自动化测试**：引入 Unity Test Framework（EditMode）为 `RunStats`、`ModifierTable` 与确定性 RNG 编写单元测试。
- [ ] **在线托管**：通过 GitHub Pages 自动部署 WebGL 版本，实现仓库主页一键试玩。
