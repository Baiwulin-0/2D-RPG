# RPG_2D

**一个用 Unity 6 + URP 2D 独立完成的 2D 横版动作 RPG 垂直切片。**
三段连击、冲刺无敌帧、反击弹反、五条技能线、背包装备、商店合成、任务对话与跨场景存档，全部跑通在一个可玩的闭环里。

`Unity 6000.4.0f1` · `URP 17.4 (2D Renderer)` · `C#` · `186 个脚本 / 约 9.2k 行`

| Boss 战 | 技能树 | 角色与装备 |
|:---:|:---:|:---:|
| ![Boss 战](docs/figs/fig5-1_boss.png) | ![技能树](docs/figs/fig5-2_skilltree.png) | ![角色与装备](docs/figs/fig5-3_inventory.png) |

---

## 这是什么

- **玩法闭环**：主菜单 → 城镇接任务 / 买东西 → 传送门进关卡 → 连击与技能战斗 → 掉落拾取 → 技能树成长 → 检查点重生 / 存档。
- **内容规模**：5 个场景、35 个预制体、65 个 ScriptableObject 配置、4 类敌人 + Boss「夜裔王」、13 件物品、3 个任务、5 条技能线共 24 个节点。
- **定位**：垂直切片（vertical slice）。目标是把操作手感、成长深度与跨场景数据一致性做扎实，而不是堆内容量。

## 技术要点

1. **轻量有限状态机 + 组件化实体**
   `Entity` 基类持有动画、刚体与状态机，玩家 13 个状态、敌人 6 个状态由 `StateMachine` 统一调度；`canChangeState` 用于死亡、领域展开等需要锁定状态的场景。
   → [`StateMachine.cs`](Assets/script/Entity/StateMachine.cs) · [`Entity.cs`](Assets/script/Entity/Entity.cs)

2. **伤害只在命中帧结算一次，且收敛到一个入口**
   攻击判定绑定在动画事件上，`BoxDetector` 只在命中帧做一次 `Physics2D.OverlapBoxAll`，不逐帧检测；最终伤害统一走 `Entity_Health.TakeDamage`（闪避 → 护甲 / 元素抗性减伤 → 击退 → 死亡），玩家与敌人共用同一套规则。
   → [`Entity_Combat.cs`](Assets/script/Entity/Entity_Combat.cs) · [`Entity_Health.cs`](Assets/script/Entity/Entity_Health.cs) · [`Entity_Stats.cs`](Assets/script/Entity/Entity_Stats.cs)

3. **数据驱动的成长系统**
   技能、物品、任务、对话全部是 ScriptableObject 配置；技能基类按 `SkillUpgradeType` 分派形态，新增一种技能形态只需加配置与分支，不改动核心战斗流程。
   → [`Skill_Base.cs`](Assets/script/SkillSystem/Skill_Base.cs) · `Assets/Data/Skill Data/`

4. **统一存档与跨场景一致性**
   `ISaveable` 接口收集背包、装备、技能树、任务、检查点、传送门与玩家坐标，序列化为 `GameData` 后 XOR 加密落盘；读档按「先数据、后位置」的顺序恢复，避免跨场景空引用。
   → [`SaveManager.cs`](Assets/script/SaveSystem/SaveManager.cs) · [`FileDataHandler.cs`](Assets/script/SaveSystem/FileDataHandler.cs) · [`GameManager.cs`](Assets/script/GameManager.cs)

## 快速开始

**环境**：Unity **6000.4.0f1**（Unity 6.4）+ URP 17.4（2D Renderer）+ Input System 1.19。
用 Unity Hub 安装编辑器时请勾选 **Windows Build Support (IL2CPP)**。

1. Unity Hub → `Add` → `Add project from disk` → 选择本仓库根目录（含 `Assets`、`Packages`、`ProjectSettings` 的那一层）。
2. 等待首次导入（约 2–5 分钟），Package Manager 会按 `Packages/manifest.json` 拉取依赖。
3. 打开 `Assets/Scenes/MainMenu.unity`，点击 Play。

**Build Settings 场景顺序**：

```text
0  Assets/Scenes/MainMenu.unity
1  Assets/Scenes/Level_0.unity     # 城镇
2  Assets/Scenes/Level_1.unity     # 关卡一
3  Assets/Scenes/Level_2.unity     # 关卡二（Boss）
```

**第一次打开常见的坑**

| 现象 | 原因与处理 |
|---|---|
| 场景发紫、材质变粉 | URP Asset 未生效：检查 `ProjectSettings → Graphics` 是否指向 `Assets/Settings/` 下的 URP Asset |
| 大量 Missing Script | `.meta` 丢失或脚本被移动：不要删 `.meta`，右键 `Reimport All` |
| 按键没反应 | `Player Settings → Active Input Handling` 需设为 `Input System Package (New)` 或 `Both`，改完重启编辑器 |
| 文字不显示 | `Window → TextMeshPro → Import TMP Essential Resources` |

**操作**：`A/D` 移动 · `Space` 跳跃（可蹬墙跳）· `Shift` 冲刺 · 鼠标左键三段连击 · `Q` 反击 · `E` 时间碎片 · 右键飞剑 · `R` 领域展开 · `F` 交互 · `C` 背包 · `L` 技能树 · `Esc` 设置

## 目录结构

```text
RPG_2D/
├─ Assets/script/          # 运行时代码（186 个 .cs）
│  ├─ Entity/              # 玩家 / 敌人 / 状态机 / 生命 / 属性 / 战斗
│  ├─ SkillSystem/         # 技能基类、五条技能线、技能对象
│  ├─ InventorySystem/     # 背包、装备、商店、仓库、合成
│  ├─ SaveSystem/          # ISaveable、GameData、JSON 读写
│  ├─ StatSystem/          # 属性、修饰器、伤害加成
│  ├─ UI/                  # HUD、背包、技能树、商店、对话
│  └─ interface/           # IDamagable / ICounterable / IInteractable / ISaveable
├─ Assets/Data/            # ScriptableObject 配置（65 个）
├─ Assets/Prefab/          # 预制体（35 个）
├─ Assets/Scenes/          # 主菜单 / 城镇 / 两个关卡
└─ docs/                   # 开发文档、架构图、测试记录
```

## 性能（实测）

Development Build，RTX 4060 Laptop / R9 7940H / 16 GB，2560×1440，Very Low 画质，关 VSync：

| 指标 | 结果 |
|---|---|
| 平均帧率（22 个敌人） | 202.3 FPS（基线 237.7，最低 35.5，1% Low 155.9） |
| 同屏技能对象（55 个） | 222.0 FPS |
| 场景加载 | 0.39 s |
| 堆内存峰值 | 1.35 GB |
| 单次存档 | 2.4 KB，写入 4.3 ms |
| 输入响应 | 2 帧（约 9 ms） |

> 以上只对测试机负责，未覆盖 GTX 1050 同级配置；压测工具见 `Assets/script/PerfTest/PerfTestRunner.cs`。

## 已知限制

- **内容量有限**：4 类敌人、2 个关卡、3 个任务，不足以支撑长时间游玩。
- **敌人 AI 以 FSM 为主**：缺少敌人之间的协同与更复杂的决策，再往上需要行为树或更分层的感知系统。
- **存档安全强度有限**：XOR 只防无意修改，不防有意分析；覆盖写入缺少原子替换，断电时有坏档风险。
- **性能数据未覆盖低配**：只在 RTX 4060 Laptop 上测过，未验证 GTX 1050 同级配置与 Windows 10。
- **技能对象未池化**：目前是 `Instantiate` / `Destroy`，高密度战斗下仍是最低帧尖峰的主要来源。

## 文档

- [架构图与流程图](docs/figs/)——分层架构、状态机、战斗结算、存档流程（上方截图亦出自此处）
- [素材来源与许可](docs/素材来源.md)

完整的开发文档（约 72 页，含需求分析、模块设计、实现说明与测试记录）为课程提交版，未随仓库公开，需要可联系我。

## 素材与许可

代码为本项目原创。美术、音频、字体为公开素材包 / 免费资源，来源与许可证正在逐一登记于 [docs/素材来源.md](docs/素材来源.md)；如某项许可不允许再分发，将替换为占位资源。

---

**关于**：本项目为个人独立开发（始于课程项目，架构与全部系统实现均为本人完成）。如有问题或建议，欢迎提 Issue。
