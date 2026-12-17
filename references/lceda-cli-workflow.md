# LCEDA-pro 原生 CLI 驱动与执行边界

本专题规范 AI 通过嘉立创EDA专业版（`lceda-pro`）或海外版（`easyeda-pro`）桌面客户端内置 CLI 驱动设计时的环境确认、API 发现、异步同步屏障、坐标约定、文件安全与异常处理。先读取 [设计规范导航](design-guidelines.md)。

> **版本时效声明：** CLI 子命令、参数、扩展 API 签名、枚举及 `.esch2`/`.epcb2`/`.epan2` 记录格式随客户端更新演进。**当前已安装客户端的 `--help`、`doc api` 与 `doc format` 输出是唯一权威**；若本文示例与已安装客户端输出冲突，一律以客户端实时输出为准。

## 1. 环境检测与版本门控

每次开启新会话驱动 CLI 前，必须先核对客户端发行版、可执行路径、版本号、本地桥接与运行模式，禁止凭记忆假定默认安装路径或混用双版本。

| 发行版 | 可执行命令 | 产品名 | Windows 默认数据目录 |
|---|---|---|---|
| 中国大陆版 | `lceda-pro`（`lceda-pro.exe`） | 嘉立创EDA专业版（JLCEDA Pro） | `%USERPROFILE%\Documents\LCEDA-Pro` |
| 海外国际版 | `easyeda-pro`（`easyeda-pro.exe`） | EasyEDA Pro | `%USERPROFILE%\Documents\EasyEDA-Pro` |

**版本与运行前置检查：**
1. **排除不支持形态：** 网页版（浏览器端）及 6.x 标准版（`lceda.exe` / `easyeda.exe`）均不支持原生 CLI；桌面客户端需 **v4.1.70 及以上**。
2. **检查版本与桥接：**
   ```bash
   lceda-pro --help          # 读取标题行精确版本号；海外版替换为 easyeda-pro
   lceda-pro doctor          # 核对 value.connected、value.bridgeVersion、value.versionMatch
   lceda-pro mode query      # 核对运行模式：ONLINE / HALF_OFFLINE / OFFLINE
   ```
   - `connected: false` 表示桌面客户端未运行，可请用户启动或按授权用 `open` 拉起窗口。
   - `versionMatch: false` 表示 CLI 与运行中的桥接版本不一致，须请用户重启或升级客户端后再操作。
   - 同一台机器同时安装 `lceda-pro` 与 `easyeda-pro` 时，必须确认本次驱动哪一个发行版，严禁跨发行版混用会话。
3. **关键 Source API 版本门控：** 确认当前版本号后再决定是否调用对应高级特性，低版本须退回稳定的画布/文档层 API 并显式验证产物：
   - `v4.1.79+`：`DMT_Project.waitForReady`、`DMT_EditorControl.waitForDocumentReady`
   - `v4.1.83+`：原理图 `SCH_Source*` 读写 API
   - `v4.1.91+`：`SCH_SourcePin.getGeometry`
   - `v4.1.106+`：`SCH_SourceDocument.waitForPersistReady` / `getPersistState`
   - `v4.1.118+`：`SCH_Document.waitForAllDocsConsistent`
4. **Shell 与路径注意事项：**
   - 传入脚本和 CLI 的路径一律使用正斜杠 `/`（如 `C:/Users/...`），含空格路径加引号。
   - Windows 环境下优先在 Git Bash 中调用 `lceda-pro`；若在 PowerShell 中调用，注意部分版本直接变量捕获 stdout 可能为空，需改用管道（如 `| Out-String`）或重定向输出到临时文件后读取。

## 2. 先查后用与渐进式 `doc` 查询

在编写任何 `invoke` 脚本或读写 `.esch2`/`.epcb2` 前，先向已安装客户端查询签名与字段定义，不凭记忆猜方法名、参数顺序或枚举值。

```bash
# 1. 关键词检索（输出小，优先使用英文关键词）
lceda-pro doc api --search Source
lceda-pro doc format --search wire

# 2. 查看单个类的方法列表及 runtime callPath（如 DMT_Project -> eda.dmt_Project）
lceda-pro doc api --class-name SCH_SourcePrimitiveWire

# 3. 查看单个方法完整参数、返回值与示例，或枚举值
lceda-pro doc api --class-name SCH_SourcePrimitiveWire --method-name add
lceda-pro doc api --class-name EPCB_LayerId
lceda-pro doc format --class-name TMSchComponent
```

**上下文保护铁律：**
- **严禁将无参的裸命令 `doc api`、`doc format`、`doc external` 输出直接回显到对话中**（单次可达 6 万+ 字符，会迅速耗尽上下文）。确需全量清单时，重定向到工程临时目录文件后仅筛选所需行。
- `--search` 与 `--class-name` / `--method-name` 互斥，不要组合使用。
- 每次查询保留精简结果在当前步骤复用，仅在客户端升级或接口报错时重新查询。

## 3. 会话管理、`invoke` 契约与响应解析

### 3.1 会话与窗口安全

| 命令 | 用途与安全边界 |
|---|---|
| `lceda-pro session list` | 查看所有活动会话的 `sessionId`、`origin`（`user` / `cli`）、工程 `path` 与标题 |
| `lceda-pro open [--path <proj>] [--headless true\|false]` | 打开 `.eprj`/`.eprj2`/`.eprj3`/`.elib` 并返回 `sessionId`；推荐半离线模式下操作本地 `.eprj3` 目录工程 |
| `lceda-pro session close --session <id> --destroy` | 仅关闭 **AI 自己通过 CLI 打开（`origin:cli`）** 的会话；必须带 `--destroy` 防止残留渲染进程 |
| `lceda-pro session abort` / `lceda-pro stop` | 仅在用户明确要求时执行；绝不对用户自行打开的窗口（`origin:user`）执行关闭或强制终止 |

### 3.2 `invoke` 执行规范与统一信封检查

```bash
lceda-pro invoke --session <session-id> --args '{"key":"value"}' --code-file tmp/step.js --timeout 120000
```

- **大段脚本一律用 `--code-file`**（或 `--code-file -` 走 stdin），避免触发 Windows 约 32 KB 命令行长度上限。
- `--args` 必须是合法 JSON 对象，在脚本内部以 `__CLI__.args` 读取；脚本主体是 async 函数体，可直接 `await` 并 `return` 可 JSON 序列化的结果。
- **双层 `ok` 判定：**
  1. 外层 CLI 返回 `{ "ok": true|false, "value": ..., "error": { "code", "message" } }`：先检查顶层 `ok`，失败即读取 `error.code` / `error.message` 定位，严禁忽略错误继续执行。
  2. 对 `invoke` 而言，顶层 `ok: true` 只表示 JS 执行完毕，**不代表业务成功**；必须检查 `value`，并在脚本内对 Source API 的内层 `res.ok === false` 主动 `throw new Error(...)`。
  3. 对 `format validate --file <path>` 而言，顶层 `ok: true` 时仍可能出现 `value.ok: false`（存在格式 ERROR），必须检查 `value.ok` 与 `value.problems`。
- **超时特性：** `--timeout` 触发 `REQUEST_TIMEOUT` 时 CLI 返回超时，但编辑器内正在运行的 JS 未必立即中止；须核查状态后再决定是否重试，避免重复写入器件或导线。

## 4. 原理图 Source API 与异步屏障

### 4.1 为什么优先使用 `SCH_Source*`

原理图编辑优先选用 `SCH_Source*`（`SCH_SourceDocument`、`SCH_SourcePrimitiveComponent`、`SCH_SourcePrimitiveWire`、`SCH_SourcePrimitiveAttribute`、`SCH_SourcePin` 及几何辅助类）：它直接操作工程源数据，无需切换激活标签页、不逐笔触发画布重绘，批量构建速度快且几何可控。

**三项关键约束：**
1. **无隐式当前页：** 每次调用必须传入完整三元定位 `{ projectId, schematicName, pageName }`，名称由 `DMT_Schematic.getAllSchematicsInfo()` 实时读取，不猜测。
2. **字面几何不自动吸附：** `SCH_SourcePrimitiveWire.add` 不自动吸附引脚、不自动合并共线线段、交叉不自动加节点，且线段必须严格水平或垂直。连线前必须先调用 `SCH_SourcePin.getGeometry()` 获取已计入旋转/镜像的真实引脚端点坐标与方向，再精确对齐导线端点。
3. **禁止向 `properties` 写入保留键：** 如 `Symbol`、`Device`、`Footprint`、`Unique ID` 等系统保留字段在 `update`/`add` 中会被拒绝（`PARAM_INVALID`），修改前先以 `doc api` 核查合法选项结构。

### 4.2 独立同步屏障（严禁凭 `sleep` 盲猜）

Source 写入返回仅代表进入持久化队列，**不代表已落盘或画布/ERC 模型已刷新**。按后续动作选择对应屏障：

| 后续动作 | 必须等待的屏障 | 关键注意 |
|---|---|---|
| 读取磁盘 `.eprj3`、交接文件或关闭会话 | `eda.sch_SourceDocument.waitForPersistReady({ projectId, timeoutMs })` | 仅本地目录工程有效；云端工程返回 `notApplicable: true` 视为成功。`PERSIST_TIMEOUT` 可加长超时重试，`PERSIST_FAILED` 为真实失败 |
| 运行 `SCH_Drc.check`、导出网表/BOM 或画布区域查询 | `eda.sch_Document.waitForAllDocsConsistent({ timeoutMs })` | **仅原理图编辑器激活时可用**；若当前激活页是 PCB，会立即返回 `ok: false, timeout: false`（表示不可用而非超时） |
| 新建/重命名/删除工程或切换工程树后 | `eda.dmt_Project.waitForReady(projectUuid, timeoutMs)` | 切换工程时传入目标 `projectUuid` |
| 打开某个原理图或 PCB 标签页准备截图或画布操作 | `eda.dmt_EditorControl.waitForDocumentReady(tabId, timeoutMs)` | 懒加载标签页必须激活并等待就绪后再操作 |

大批量器件（>25 个）建议按每批 20–25 个分批调用并适当提高 `--timeout`，每批落盘后将关键返回值留存为 JSON 证据。

## 5. PCB 文档层 API 与自动布线边界

- **PCB Source 处于 `@alpha`：** `PCB_SourcePrimitiveComponent`、`DMT_Source*` 等在当前版本可能无公开文档或处于实验态，不得默认可用。PCB 布局、板框、走线、规则查询、DRC 与导出应使用稳定的文档/画布层 API（`PCB_Document`、`PCB_PrimitiveComponent`、`PCB_PrimitiveLine`、`PCB_PrimitivePolyline`、`PCB_Drc`、`PCB_ManufactureData`、`PCB_Net` 等，具体方法以 `doc api` 查询为准）。
- **命令组事务保护：** 对 PCB 执行批量移动、布线或铺铜修改时，优先使用 `pcb_Document.beginCommandGroup` / `commitCommandGroup` / `rollbackCommandGroup`，确保异常时整批回滚，不留残损半成品。
- **原理图同步至 PCB（`importChanges`）：** 调用 `eda.pcb_Document.importChanges(...)` 前须先确保原理图已保存且完成 ERC/网表检查；同步后立即复核新增/删除器件、封装变化与已确认结构件坐标。
- **自动布线作业模式边界：** `PCB_Document.startAutoRouting({ optimization: 2, engineConfig })` 采用异步作业模式（`getAutoJobStatus` 轮询至 `completed` / `failed` / `canceled`，`getAutoJobLog` 读取日志；超时/取消不提交几何）。注意在 `ULTRA_FAST`（`optimization: 2`）模式下，待布网络范围由 `engineConfig.classes` 与 `skipNets` 控制，外层参数可能被忽略且非法层名会直接报 `INVALID_PARAM`。详细工程边界见 [走线几何与层间耦合](routing-geometry-and-coupling.md#15-自动布线引擎与手工保护边界)。

## 6. 坐标体系、文件系统与安全红线

### 6.1 坐标、单位与角度

| 域 | 单位与原点约定 | 角度约定 |
|---|---|---|
| 原理图（Schematic） | 单位 `10 mil`；原点在图页**左下角**，Y 轴**向上**（A4 图框约 `1170 × 825`） | API 逆时针为正；磁盘 `.esch2` 中 `COMPONENT.rotation = (360 - API angle) % 360` |
| PCB | 单位 `mil`（`1 mm = 39.3700787 mil`）；常用层如顶层 `1`、板框层 `11`（以 `EPCB_LayerId` 实时查询为准） | API 与磁盘 `COMPONENT.angle` 一致，逆时针为正 |

### 6.2 `.eprj3` 双向同步防竞态与安全导出

1. **禁止竞态写盘：** `.eprj3` 文件夹工程与打开的桌面客户端保持实时双向同步。工程打开期间，**禁止 AI 直接读写磁盘上的 `.esch2` / `.epcb2` 源文件**，应统一通过 CLI + API 驱动；离线生成源文件时须在工程关闭状态下生成，并用 `lceda-pro format validate --file <path>` 校验通过后再打开。
2. **文件写入白名单：** `SYS_FileSystem` 仅允许读写 `eda.sys_FileSystem.getProjectsPaths()` 返回的工程根目录及其子目录；写入前实时查询合法根目录，确认目标路径。
3. **无覆盖陷阱：** `saveFileToFileSystem(uri, fileData, fileName?)` 当前不提供强制覆盖参数，目标文件已存在时会直接返回 `false`。重导出前须检查返回值，必要时先 `deleteFileInFileSystem(uri)` 或写入带版本号的新目录，并在磁盘核对文件存在且非空。
4. **下单 API 红线：** `getPcbOrderUrl` / `getComponentsOrderUrl` / `getSmtComponentsOrderUrl` 等接口会静默跳过部分弹窗并生成真实订单数据。**未经用户明确确认，严禁自动调用下单接口或用 `sys_Window.open` 打开下单页**；常规投板准备只导出 Gerber、钻孔、BOM、坐标与 3D 文件交由用户核查。
5. **MCP 模式兼容：** 若当前环境已通过 `lceda-pro --mcp stdio|http` 或桥接 MCP 暴露等价工具，本专题的所有工程门控、屏障等待、安全边界与原生验证要求同样适用。
