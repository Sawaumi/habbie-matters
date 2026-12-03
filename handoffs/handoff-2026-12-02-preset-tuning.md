# Handoff — repechage-recoil-experiment

> 本项目保留的历史 handoff 文档；已归档到 `handoffs/`，请勿覆盖。
> 创建：2026-12-02；最后更新：2026-12-03。

- 日期：2026-12-02 ~ 2026-12-03
- 仓库：https://github.com/Sawaumi/repechage-recoil-experiment（public）
- 本机开发路径：`E:\stuff\gameDev\HTML\repechage`
- 分支：`main`（跟踪 `origin/main`）
- 代码提交：`8dbb10b` Apply latest tuned values to all presets；本 handoff 作为其后的提交加入。
- 线上：https://sawaumi.github.io/repechage-recoil-experiment/ （GitHub Pages：`main` / 根目录）
- 设计规范：`guidelines/design.md`（唯一事实；2.1 为 AR 出厂值，2.3 为六预设覆盖表）
- 项目文档：`README.md`、`AGENTS.md`

## 当前状态

- 单文件 WebGL FPS 原型；`index.html` 包含全部 HTML/CSS/JS，three@0.160.0 与 lil-gui@0.19.2 由 importmap 从 unpkg 加载。
- 六套手感预设（面板顶部下拉）已写入用户最终调参值：
  - `AK (CS)`：600 RPM、hold、灵敏度 0.001、玩家高度 1.8、`hipBulletFollow 0.9`；
  - `AR (COD)`：850 RPM、toggle、`curveStep 30`、`recoveryDelay 140`、`horizontalFixed -0.004`；出厂值即 `DEFAULT_CONFIG`；
  - `AR (JE)`：600 RPM、FOV 105/45、toggle、`verticalKick 0.011`、`horizontalFixed -0.012`、独立曲线；
  - `SMG (TTF2)`：1080 RPM、移速 9、FOV 110/56、开启跟枪减抖；
  - `SMG (DL)`：570 RPM、移速 7、开镜移速倍率 1、FOV 90/60、单点后坐曲线；
  - `SG (DL)`：95.4 RPM、auto、玩家高度 2.2、FOV 90/75、垂直后坐 0.06、强枪模冲击。
- 靶场新增两排左右往复移动靶（共 4 个）：z=-15 与 z=-25，每排 baseX=±5，正弦振幅 3.5m；z=-15 速度 1.1、z=-25 速度 1.0，同排反相。每帧更新 x 并调用 `group.updateMatrixWorld(true)`，移动中仍可正常命中。
- 射速滑块：范围 `0.1 ~ 1200`，步长 `0.05`；数字框输入低于 0.1 会被钳制回 0.1。
- Move 新增 `firingMovePenalty`（开火移速惩罚，%）、`firingMovePenaltyDuration`（持续 ms）与 `standHeight`（玩家高度）：
  - 每次 `fireShot()` 把 `firePenaltyTimer` 设为 `firingMovePenaltyDuration / 1000`，只刷新不叠加；计时结束自动退出惩罚，与是否按住左键无关；
  - 惩罚期间 `maxSpeed` 乘以 `1 - penalty/100`，与下蹲 / 开镜倍率叠乘。
- Recoil 新增 `fireMode` 下拉：`auto` 按住连发，`semi` 每次点击只发一发（`semiShotQueued`）；SG (DL) 默认 semi。
- 后坐回正只由 `timeSinceLastShot > recoveryDelay` 启动，不再检查 `firing`；按住左键不会阻止回正。
- Viewmodel 新增「后坐力旋转中心 (Pivot Δ)」子组：`pivotX/Y/Z`（±0.3m，默认 0），实际旋转轴 = `(0,0.002,-0.29) + (pivotX,pivotY,pivotZ)`。
- Viewmodel 新增 `bobLength`（步频长度倍率，0.2–3.0，默认 1）：phase 增量除以 `bobLength`，越大摆动周期越长、越慢；幅度仍由 `bobAmp` 控制。
- 当前面板：50 个滑块 + 1 复选框 + 3 下拉（预设 / fireMode / adsMode）+ 曲线编辑器。
- 预设机制：
  - `PRESET_LABELS` / `FACTORY_PRESETS` / `PRESETS` / `activePreset`；
  - 切换时先把当前 `CONFIG` 快照存回原预设，再深拷贝目标预设进 `CONFIG`，刷新 GUI、全息外圈与曲线编辑器；
  - 任一控件 / 曲线变化立即写回当前预设（内存）；本地开发同时写 localStorage；
  - 线上不持久化，但会话内切换保留各预设改动。
- **开屏默认固定为 `AR (JE)`**：启动时忽略 localStorage 里的上次 `active`，但各预设参数仍会恢复；`DEFAULT_PRESET` / `LEGACY_SEED_PRESET` 分离（旧单配置只作为 AR (COD) 种子）。
- 面板底部新增：
  - **Export All Presets**：一键复制 `{ version, active, presets }` 完整 JSON；
  - **Import All Presets**：优先从剪贴板读取并导入全部预设，失败/为空时弹出粘贴框；校验后覆盖六个预设并应用 JSON 中的 `active`。
- 本地存储：
  - 主 key `repechage.presets.v1`：`{ version: 1, active, presets: { 五个预设: 完整 CONFIG } }`；
  - 旧 key `repechage.config.v1` 仅用于迁移为 AR 初始值，首次保存后删除；
  - 仅在 `localhost` / `127.0.0.1` / `::1` 启用；其他 host 清除两个 key。

## 本次调参事故与教训

- 用户在 **Firefox** 的 `http://127.0.0.1:8020` 调参，页面确实实时写入了 Firefox 的 localStorage；但 agent 连接的是 **Chrome**，读不到 Firefox 的存储。
- localStorage 按「浏览器 + origin（协议 + host + 端口）」隔离；换浏览器、换 `localhost`/`127.0.0.1`、换端口都会得到不同的存储。
- 以后交接：在原调参页面点 **Export All Presets**（或 DevTools 执行 `copy(localStorage.getItem('repechage.presets.v1'))`），把 JSON 发回；不要依赖 agent 直接读取另一个浏览器的存储。
- 线上 Pages 不持久化，刷新会回到代码中的出厂值；线上调参必须先导出。

## 已验证

用 headless Chrome（临时副本 + DOM 测试脚本）验证：

- 页面加载无 JS 异常，50 个滑块 + 3 个下拉（预设 / fireMode / adsMode）+ 4 个底部按钮（Reset / Copy / Export All / Import All）齐全。
- 无本地存储时开屏选中 `AR (JE)`，读取值 600 RPM / FOV 105+45 / walk 6.5；加载已有预设参数时仍开屏 JE。
- 逐预设切换读取：AR 850/toggle，AK 600/hold，JE 600/FOV 105/45/walk 6.5，TTF2 1080/hold，DL 570/hold，SG 95.4/auto/FOV 90/75/height 2.2，均与用户 JSON 一致。
- Move 组读取到「开火移速惩罚 (%)」= 30、「开火惩罚持续 (ms)」= 250、「玩家高度」= 1.7；Viewmodel 读取到「步频长度 (倍率)」= 1。
- 行为测试：auto 按住 1 发/帧；semi 按住不连发、排队 1 发后清除；`firing=true` 时累积后坐仍会回正；惩罚计时 0.5 → 0.4 → 0；惩罚速度 2.25 vs 正常 4.5（JE 4.5 的 50%）；pivot 实际值随 Δ 正确偏移。
- 移动靶测试：`targets.length = 9`（5 静态 + 4 移动），移动排行 z=-15 / -25，baseX=±5；推进 1s 后 x 由 ±4.82 变为 ∓1.81 / ±3.25，body 世界矩阵 x 与 group x 一致。
- 射速数字框输入 0.05 被钳制为 0.1；输入 0.15 保持 0.15。
- Import All 测试：空剪贴板 → 弹窗；导入 bundle → 预设覆盖、active 切换、弹窗关闭；刷新后仍开屏 JE，且导入值保留；缺失的预设用出厂值补齐。
- 预设切换 / 实时写回 / Reset / 本地持久化 / 旧 key 迁移 / 非本地 host 不持久化等机制保持正常。

## 继续开发

- 调参闭环：切换预设 → 调整 → **Export All Presets** → 把 JSON 发回 → 写回 `DEFAULT_CONFIG` / `FACTORY_PRESETS` → 更新 `guidelines/design.md` → 验证 → commit / push `main`。
- 后续推送仍应逐次确认（push 即上线）。

## 环境与坑

- Git 在本机 PATH 中；用户 `Sawaumi <sawaumi@foxmail.com>`。
- Chrome `browse` 扩展可用；若 `paired-offline` 可启动 Chrome 重新连接。备用验证：`C:\Program Files\Google\Chrome\Application\chrome.exe --headless=new --dump-dom ...`。
- 本地持久化仅在 localhost/127.0.0.1/::1 生效；跨浏览器不可见。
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
