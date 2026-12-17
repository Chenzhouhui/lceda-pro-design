# easyeda-pro-design Skill

面向 **嘉立创EDA专业版（EasyEDA Pro / JLCEDA Pro）** 及原生 **`lceda-pro` / `easyeda-pro` CLI** 的端到端原理图与 PCB 硬件工程设计 Skill。

涵盖从需求输入、器件一体化选型与立创商城料号（`Cxxxx`）绑定、Source API 精准原理图绘制与 ERC/网表核验、受控原理图转 PCB（ECO）、规则基线读取、模块化布局与结构件保护、叠层回流与电源完整性、高速/敏感/RF 接口设计、通道工整度与自动布线边界、铺铜重建与原生 DRC，到嘉立创制板/SMT 资料包（Gerber / BOM / 坐标文件）核对的完整闭环。

入口文件为 [SKILL.md](SKILL.md)，Agent 会按渐进披露原则仅按当前任务需要加载 `references/` 下的对应专题，避免无效占用上下文窗口。

## 目录结构

```text
easyeda-pro-design/
├─ SKILL.md                                     # Skill 入口：任务范围、渐进加载路由、核心硬约束与交付判据
├─ README.md                                    # 使用说明、安装方式与提示词模板
├─ LICENSE                                      # MIT 开源许可
└─ references/
   ├─ design-guidelines.md                      # 统一工程原则、证据分级、来源边界与总控导航
   ├─ lceda-cli-workflow.md                     # 原生 lceda-pro / easyeda-pro CLI 驱动规范、版本门控、Source/Canvas API 与安全边界
   ├─ schematic-design.md                       # 原理图模块化设计、立创商城一体化选型、Source 精准连线、关键电路核查与 ECO 同步
   ├─ layout-and-mechanics.md                   # PCB 布局输入、模块化分区、网络功能分组、板框与已确认结构件基线保护、装配间距
   ├─ stackup-return-power.md                   # 嘉立创标准层压结构绑定、连续参考面与换层回流、开关电源高频环路、去耦与载流
   ├─ signal-and-interface.md                   # 模拟/音频、晶振/复位、Kelvin 采样、高速差分/时序、ESD、CAN/RS-485 与 RF/天线净空
   ├─ routing-geometry-and-coupling.md          # 走线转角定义、通道骨架、工整度整理、自动布线保护边界与层间/同层耦合
   ├─ manufacturing-and-jlc.md                  # 嘉立创 PCB/SMT 工艺、专业版设计规则与常用线宽、铺铜/填充/区域流程与投板资料核对
   └─ review-checklists.md                      # 统一问题记录格式及原理图、ECO、关键网络、布局、布线、制造/SMT 分阶段评审清单
```

## 运行前提（使用原生 CLI 驱动时）

- 安装 **嘉立创EDA专业版桌面客户端 v4.1.70 及以上版本**（国内大陆版可执行文件为 `lceda-pro`，海外国际版为 `easyeda-pro`；网页版与旧版 6.x 标准版不支持原生 CLI）。
- 推荐使用桌面客户端 **半离线模式（`HALF_OFFLINE`）** 配合本地 `.eprj3` 文件夹工程，由 AI 通过 CLI + 扩展 API（原理图优先 `SCH_Source*`、PCB 使用稳定 `PCB_Primitive*` / `PCB_Document`）驱动，避免并发篡改磁盘源文件。
- 每次新会话开始时，Agent 会自动核对 `lceda-pro --help`、`lceda-pro doctor`、`lceda-pro mode query`，并以当前安装客户端的 `--help` 与渐进式 `doc api` / `doc format` 输出作为唯一接口权威。

## 安装方式

将整个 `easyeda-pro-design` 目录（至少保留 `SKILL.md` 和 `references/`）复制到对应 AI 客户端的 Skill 目录即可：

- **Antigravity：**
  - 工程级：`<项目根目录>/.agents/skills/easyeda-pro-design`
  - 全局级：`~/.gemini/config/skills/easyeda-pro-design`
- **Claude Code：**
  - `~/.claude/skills/easyeda-pro-design`（Windows 为 `%USERPROFILE%\.claude\skills\easyeda-pro-design`）
- **Codex：**
  - `%USERPROFILE%\.codex\skills\easyeda-pro-design`（或 `%CODEX_HOME%\skills\easyeda-pro-design`）
  - **注意：** 部分版本的 Codex 在 Skill 目录内存在 `README.md` 时可能无法正确识别 Skill，若安装至 `.codex/skills/` 后未被发现，请仅保留 `SKILL.md` 和 `references/`（移除该安装副本中的 `README.md`）。

也可以不安装，直接在对话中指定 `SKILL.md` 的绝对路径让 Agent 按需读取。

## 推荐提示词模板

### 1. 首次接手工程（只读体检，推荐先执行）

```text
请读取并遵循 <SKILL.md 的实际路径>，按需加载对应参考文档。

请通过原生 lceda-pro CLI 检查当前嘉立创EDA专业版工程（路径：<工程路径或当前已打开会话>）：
1. 核对客户端版本、运行模式、工程结构（原理图页与 PCB）、已有设计规则、叠层、板框与结构件状态；
2. 列出缺失的设计输入、潜在 ERC/DRC 或物料封装风险；
本次仅做只读审查，不修改工程文件。
```

### 2. 全流程或阶段性设计指令

```text
请读取并遵循 <SKILL.md 的实际路径>，按需加载对应参考文档。

目标：<从零绘制原理图 / 补全并审查原理图 / 同步原理图到 PCB / 完成 PCB 布局 / 关键网络布线与铺铜 / 局部整理优化 / 投板与 SMT 资料准备>
范围：<全板，或明确的功能模块、原理图页、器件、网络组与区域>
必须保持：<已确认板框、固定连接器与安装孔坐标、天线净空、指定叠层、已有有效规则等基线>
制造与贴片条件：<嘉立创层数/标准层压编号/板厚/铜厚/阻抗要求；是否走嘉立创 SMT 经济型或标准型、优先基础库；未知项标为待确认>
修改权限：<允许通过 lceda-pro CLI 修改原理图/PCB；是否允许调整可移动器件；是否仅审查>
验收要求：<原生 SCH_Drc / PCB_Drc 详细结果、网表/BOM 核对、最终重建铺铜、逐层截图视觉复核、导出文件路径；严禁自动触发下单>
```

### 3. 常见场景速查

| 场景 | 示例指令 |
|---|---|
| 新建原理图 | 按 `easyeda-pro-design` 通过 `lceda-pro` CLI 绘制 `<板子功能>` 原理图，优先立创商城基础库真实器件，用 Source API 精准连线，完成后运行 `SCH_Drc`、导出网表/BOM 并截图复核。 |
| 原理图审查 | 按 `easyeda-pro-design` 只读审查当前原理图的电源树、器件封装/料号、悬空引脚、隐性短路与 LAYOUT 注释，按严重度输出带定位的问题清单。 |
| 同步并布局 | 按 `easyeda-pro-design` 核对 ECO 差异后同步原理图到 PCB，保持已确认的板框和接口坐标，完成模块化布局、关键局部电路与可布线性检查。 |
| 走线与铺铜 | 按 `easyeda-pro-design` 先完成网络功能分组和通道骨架，优先处理电源环路、晶振、差分与敏感采样，最后重建全部铺铜并执行逐层视觉检查与详细 DRC。 |
| 投板与 SMT 准备 | 按 `easyeda-pro-design` 复核最终已验证版本，导出 Gerber、钻孔、BOM 和坐标文件到工程输出目录，并列出嘉立创 DFM 与 SMT 极性旋转零位待核查项（不触发下单）。 |

## 核心设计特点

1. **原理图 + PCB 端到端闭环：** 覆盖立创专业版“器件一体化绑定（符号 + 封装 + 3D + 商城编号 `Cxxxx`）”特性，打通原理图设计、网表/ERC、受控 ECO 同步、PCB 布局布线与嘉立创制造/SMT 交付。
2. **原生 `lceda-pro` CLI 深度适配：** 明确区分 `SCH_Source*`（首选，含字面几何不自动吸附与独立异步屏障 `waitForPersistReady` / `waitForAllDocsConsistent`）与 PCB 文档层 API（命令组事务保护与 `startAutoRouting` 保护红线），严禁裸跑全量 `doc` 撑爆上下文，严禁并发篡改双向同步的 `.eprj3` 源文件。
3. **严肃硬件工程纪律：** 区分硬约束、计算值、原生实测、经验候选与案例观察；严禁“自动布通 + 零 DRC”冒充 SI/PI/热/安规/工整度通过；所有评审结论统一附定位、证据与状态。

## 参考与致谢

- 工程组织架构、渐进披露设计与 PCB 布局布线评审方法论参考借鉴了开源项目 [zhbi98/pcb-layout-design](https://github.com/zhbi98/pcb-layout-design)。
- CLI 驱动契约与扩展 API 规范参考了嘉立创EDA专业版官方文档（[prodocs.easyeda.com](https://prodocs.easyeda.com/cn/)、[cli-for-ai.md](https://prodocs.easyeda.com/docs/cli-for-ai.md)）及开源 CLI 指南 [easyeda/easyeda-cli-skill](https://github.com/easyeda/easyeda-cli-skill)。
- 工艺与信号完整性机制参考了嘉立创公开工艺文档及 TI / ADI / NXP 公开应用笔记、IPC 标准目录。

## License

MIT License — 详见 [LICENSE](LICENSE)。
