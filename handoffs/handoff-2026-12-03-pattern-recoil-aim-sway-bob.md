# Handoff — repechage-recoil-experiment

- 日期：2026-12-03
- 仓库：https://github.com/Sawaumi/repechage-recoil-experiment（public）
- 本地路径：`E:\stuff\gameDev\HTML\repechage`
- 分支：`main`，工作区干净，HEAD `8f205ed`，与 `origin/main` 同步
- 线上：https://sawaumi.github.io/repechage-recoil-experiment/ （Pages 从 `main` 根目录构建）
- 当前本地服务器：http://127.0.0.1:8020/ （仍在运行）

## 先读

- **唯一设计事实**：`guidelines/design.md`。改行为/参数/默认值前先更新它，再改 `index.html`。
- **agent 约束**：`AGENTS.md`。
- **仓库内历史 handoff**：`handoffs/handoff-2026-12-02-preset-tuning.md`（更详细的历史与调参记录）。
- 运行/验证/部署：`README.md`。

## 当前实现（只写差异，细节看 design.md）

- 单文件 `index.html`：three@0.160.0 + lil-gui@0.19.2，无构建。
- 面板：50 个滑块 + 1 复选框 + 3 下拉（预设 / fireMode / adsMode）+ 曲线编辑器。
- 6 套预设：`AK (CS)`、`AR (COD)`、`AR (JE)`、`SMG (TTF2)`、`SMG (DL)`、`SG (DL)`。
  - 开屏固定 `AR (JE)`，忽略 localStorage 里的上次 active；各预设参数仍会恢复。
  - 预设切换实时写回内存；本地开发写 localStorage；线上不持久化。
  - `Export All Presets` / `Import All Presets` 已实现。
- 最近相关提交：
  - `8dbb10b` 最新六套调参值；
  - `1970367` 两排左右往复移动靶（z=-15/-25，共 4 个）；
  - `a631909` fireMode（auto/semi）、后坐回正只看 recoveryDelay、pivot ΔXYZ、玩家高度、开火移速惩罚；
  - `e2c0cf2` bobLength（步频长度倍率）。
- 当前后坐：注入式 `pendingPitch/Yaw` + `vertCurve/horizCurve` + `firstShotMult`/crouch/ADS 倍率 + 跟枪减抖；回正仅由 `timeSinceLastShot > recoveryDelay` 启动。
- 当前 Viewmodel：弹簧 kick + drift 随机扰动 + `pivotX/Y/Z` 旋转中心 + 步频 `bobFreq/bobAmp/bobLength`。
- 注意：这是 `main` 的 lil-gui 版本，不是早期的 `hybrid-handling` 分支（无 free-aim/TAC/换弹/真瞄点那一套）。不要混用两套代码。

## 下一步工作（本次 handoff 的重点）

### 1. CS 风格 pattern recoil（可在现有 recoil 模式下切换）

- 目标：保留当前“曲线/注入式”后坐，新增一套可选的 **CS 风格固定弹道 pattern**，在 Recoil 面板用下拉切换。
- 需要先定：
  - 新字段名与结构（例如 `recoil.mode: 'curve' | 'pattern'` + `patternPitch[]` / `patternYaw[]`，或二维点表）；
  - pattern 按 `shotCount` 取第 N 发，还是按连续开火时间取；
  - 与 `firstShotMult`、`crouchMult`、`adsMult`、`fireMode`、`smoothing` 的叠乘关系；
  - `shotCount` 何时归零（当前 recoveryDelay 触发时），pattern 是否随之复位；
  - 是否提供 pattern 编辑器/导入导出；至少保证预设、localStorage、Import/Export 能保存新字段。
- 现有代码入口：`fireShot()`、`sampleRecoilCurve()`、`pendingPitch/Yaw`、12.4 自动回正、GUI `fRecoil`。

### 2. Aim sway（瞄准晃动）

- 明确是“镜头 sway”还是“枪模/瞄具 sway”，避免与现有 `swayAmount` / `swayRotAmount`（甩枪惯性）重复。
- 建议参数归入 Aim 或 Viewmodel，支持 ADS 衰减、回中速度、最大幅度；鼠标输入驱动，不要影响已调好的 pattern/曲线基准。
- 需要在 `design.md` 明确它与 `frameDX/frameDY`、ADS、`viewmodelRoot.rotation` 的关系。

### 3. 细化移动时的晃动

- 现状：`phase += dt * bobFreq * (0.55+0.45*moveRatio) / bobLength`，`bobX=cos(phase)*amp`、`bobY=|sin(phase)|*amp`，ADS 衰减。
- 可考虑拆分横向/纵向/旋转分量、方向相关（前后/左右）、落地/急停过渡；新增参数需同步 GUI、design 2.1/2.3/13、AGENTS 滑块计数。
- 注意 `bobLength` 是周期倍率，`bobAmp` 是幅度，二者语义不要混。

## 工作流与坑

- 调参：面板 → **Export All Presets** → 把 JSON 发回；localStorage 按「浏览器 + origin」隔离（Firefox 的数据 Chrome/agent 读不到；`localhost` 与 `127.0.0.1`、不同端口也是不同存储）。
- 修改顺序：先更新 `guidelines/design.md` → 改 `index.html` → 本地 8020 验证 → commit；**push `main` 前必须得到用户确认**（push 即上线）。
- 验证：浏览器控制台无报错、canvas/枪模/靶场、滑块计数、预设切换、fireMode、移动靶命中、Import/Export。
- 自动化验证可用 headless Chrome + 临时副本注入 DOM/模块测试脚本；`browse` 扩展可用，但 Pointer Lock 在自动化 Chrome 中可能被拒绝，真实手感需用户人工验收。
- 本地开发持久化只在 `localhost` / `127.0.0.1` / `::1` 生效；线上刷新回出厂值。

## 建议技能

- `prototype`：先快速验证 pattern recoil / aim sway 的手感方向，再落正式实现。
- `codebase-design`：设计 recoil mode 的接口与参数结构，避免把 pattern 逻辑塞进 `fireShot()`。
- `diagnosing-bugs`：出现后坐/晃动异常或控制台报错时。
- `code-review`：合并较大改动前。
- `writing-for-agents`：修改 `AGENTS.md` / `README.md` / 设计说明时。
- `handoff`：下次会话结束时。

## 不要重复

- 参数/默认值/面板表：`guidelines/design.md` 第 2.1 / 2.3 / 6 / 8 / 13 节。
- 历史调参与环境记录：`handoffs/handoff-2026-12-02-preset-tuning.md`。
- 运行/部署：`README.md`。
