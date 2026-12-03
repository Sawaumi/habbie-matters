# Handoff — repechage-recoil-experiment

> 本项目保留的 handoff 文档。用户明确批准：作为“handoff 只放临时目录”规则的例外，提交进仓库。

- 日期：2026-12-03
- 仓库：https://github.com/Sawaumi/repechage-recoil-experiment（public）
- 本机开发路径：`E:\stuff\gameDev\HTML\repechage`
- 分支：`main`（跟踪 `origin/main`）
- 代码提交：`18b58f5` Add AR (JE) preset as a copy of AR (COD)（包含 `04fee65` / `0823522`）；本 handoff 作为其后的提交加入，并随本次 `main` 推送上线。
- 线上：https://sawaumi.github.io/repechage-recoil-experiment/ （GitHub Pages：`main` / 根目录）。
- 设计规范：`guidelines/design.md`（唯一事实；含 2.3 预设表）
- 项目文档：`README.md`、`AGENTS.md`

## 当前状态

- 单文件 WebGL FPS 原型；`index.html` 包含全部 HTML/CSS/JS，three@0.160.0 与 lil-gui@0.19.2 由 importmap 从 unpkg 加载。
- 已新增五套手感预设，面板顶部下拉切换：
  - `AK (CS)`：慢射速、强首发、明显后坐、移速偏慢；
  - `AR (COD)`：当前调好的手感，出厂值就是 `DEFAULT_CONFIG`；
  - `AR (JE)`：暂时完整复制 `AR (COD)` 数据，后续独立调校；
  - `SMG (TTF2)`：高射速、低单发后坐、高机动、开启跟枪减抖；
  - `SMG (DL)`：中高射速、枪模晃动更强，后坐介于 AR 与 TTF2 之间。
- 预设数据：
  - `PRESET_LABELS` / `FACTORY_PRESETS` / `PRESETS` / `activePreset`；
  - 切换时先把当前 `CONFIG` 快照存回原预设，再深拷贝目标预设进 `CONFIG`，刷新 GUI、全息外圈与曲线编辑器；
  - 任一控件 / 曲线变化都立即写回当前预设（内存）；本地开发同时写 localStorage；
  - 线上不持久化，但会话内切换仍保留各预设改动。
- 本地存储：
  - 主 key `repechage.presets.v1`：`{ version: 1, active, presets: { 五个预设: 完整 CONFIG } }`；
  - 旧 key `repechage.config.v1` 仅用于迁移为 AR 初始值，首次保存后删除；
  - 仅在 `localhost` / `127.0.0.1` / `::1` 启用；其他 host 清除两个 key。
- `Reset Preset` 只重置当前预设到其出厂值；`Copy Config JSON` 仍复制当前 `CONFIG`。
- 设计文档已同步：`guidelines/design.md` 第 2 / 2.2 / 2.3 / 13 / 15 节；`AGENTS.md`、`README.md` 已更新。

## 已验证

用 headless Chrome（`--headless=new --dump-dom` + 临时注入测试脚本）在本地服务器验证，`browse` 扩展当时为 `paired-offline`：

- 页面加载无 JS 异常，canvas 渲染，43 个滑块 + 预设下拉（5 项）齐全。
- 切换 `AK (CS)` → 修改 RPM → 切到 `AR` → 切回 `AK`：修改保留（实时存回预设）。
- `AR (JE)` 初始值与 `AR (COD)` 相同（RPM 650）；修改 JE 后切到 COD 再切回，JE 保留自己的修改。
- localStorage 写入五个预设与 `active`；切换后 `active` 正确。
- `Reset Preset` 恢复当前预设出厂值。
- 刷新后恢复上次预设与调参（本地）。
- 旧 `repechage.config.v1` 迁移为 AR 初始值成功（测试 RPM 800）。
- 非本地 host（映射 `example.test`）不读/写 localStorage，加载默认 AR，会话内切换仍保留改动。
- 截图确认面板顶部「手感预设 (Preset)」显示 `AR (COD)`。

## 继续开发

- 手感调参闭环：切换预设 → 调整滑块/曲线 → 满意后 **Copy Config JSON** → 写回 `DEFAULT_CONFIG`（AR）或 `FACTORY_PRESETS` 对应项 → 本地验证 → 用户确认后再 commit / push `main`。
- 四套新预设（AK / AR(JE) / TTF2 / DL）的数值初值需要用户人工试玩后微调；`AR (JE)` 目前刻意与 `AR (COD)` 相同。
- 设计规范：`guidelines/design.md`；改行为/默认值前先更新它。
- `main` 已按用户本次要求推送；后续推送仍应逐次确认。

## 环境与坑

- Git 在本机 PATH 中；用户 `Sawaumi <sawaumi@foxmail.com>`。
- Chrome `browse` 扩展本会话曾掉线（`paired-offline`）；可让用户打开 Chrome 重新配对。备用验证方式：`C:\Program Files\Google\Chrome\Application\chrome.exe --headless=new --dump-dom ...`，或对临时副本注入 DOM 测试脚本。
- 本地持久化仅在 localhost/127.0.0.1/::1 生效；测试线上行为可用 `--host-resolver-rules="MAP example.test 127.0.0.1"`。
- 预设存储 key：`repechage.presets.v1`；旧 key：`repechage.config.v1`（只迁移）。
- 项目没有自动化测试；手感验收由用户人工完成。
- 页面运行时需要联网加载 unpkg CDN。

## 建议技能

- `diagnosing-bugs`：出现手感异常、性能回退或控制台报错时。
- `code-review`：合并较大改动前。
- `writing-for-agents`：再修改 `AGENTS.md` / `README.md` 时。
- `handoff`：下次会话结束时。

## 不要重复

- 运行、调参、部署细节：`README.md`
- 当前设计事实：`guidelines/design.md`
- 历史需求：`guidelines/fps.md`（非规范）
- agent 约束：`AGENTS.md`
