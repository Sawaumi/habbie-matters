# Handoff — repechage-recoil-experiment

> 本项目保留的 handoff 文档。用户明确批准：作为“handoff 只放临时目录”规则的例外，提交进仓库。

- 日期：2026-12-02
- 仓库：https://github.com/Sawaumi/repechage-recoil-experiment（public）
- 本机开发路径：`E:\stuff\gameDev\HTML\repechage`
- 分支：`hybrid-handling`（从 `main` 的 `bfb136f` 拉出）
- 代码提交：`8cb7939` Refactor weapon handling into tacti-cade true-sight system；本 handoff 作为其后的提交加入。
- 线上：https://sawaumi.github.io/repechage-recoil-experiment/ 仍是 `main` 旧版本；本分支**未推送、未合并**。
- 规范：`guidelines/fps.md`（基础）、`guidelines/hybrid-handling.md`（武器系统）
- 项目文档：`README.md`、`AGENTS.md`

## 当前状态

- 单文件 WebGL FPS 原型，`index.html` 包含全部 HTML/CSS/JS；three@0.160.0 通过 importmap 从 unpkg 加载，无构建、无 npm。
- 已按 `guidelines/hybrid-handling.md` 完成 Tacti-cade 重构：
  - `window.WEAPON_CONFIG` 六个模块 A–F 共 32 个数值参数 + 2 个开关；全部绑定到右上角原生面板 `#tacticade-tuner-panel`（滑块 + 数字框，改后即时生效）。
  - 原生面板：A–F 手风琴、Tab/F1 显隐、重置、导出 JSON、Alt/点击面板释放 PointerLock。
  - `Spring3D` 二阶弹簧驱动枪模位置 / 旋转；开火脉冲注入；镜头后坐按 `weightRatio` 拆分并回正。
  - 三姿态：HIPFIRE / ADS（按右键，`adsTime` 线性过渡）/ TAC-STANCE（ADS 时按 V，35° Roll + 右下方偏移 + 绿色激光）。
  - 腰射微死区自由瞄准（`freeAim`，圆形钳制 + 松手回中），叠加到枪模旋转，因此真瞄点弹道随之偏转。
  - 真瞄点 Hitscan：枪口骨骼世界坐标 + 世界前向（含弹簧、摆动、死区、贴墙旋转）+ 散布锥；曳光与弹孔均从枪口出发。`trueSightMode=false` 时改为屏幕中心。
  - 枪管贴墙缩回（`barrelLength` / `wallPushbackMax`）与掩体依托（胸口前下 30°、0.8m；ADS 时触发，后坐力 × `bracingRecoilMult`，显示 BRACED）。
  - 双速换弹：单击 R 战术保留换弹；`doubleTapWindow` 内再按 R 打断并转极速甩匣（余弹清零、1.35s、1.6x 动画）。
  - 左上遥测：姿态 / 环境 / 真瞄点像素偏移 / 弹簧角速度 / 弹药与换弹状态；随 Tab/F1 与面板一同隐藏。
- 旧 lil-gui 面板与 `DEFAULT_CONFIG` 已移除；基础移动 / FOV 参数放在内部 `BASE` 对象。`DEFAULT_WEAPON_CONFIG` 仅作重置快照。
- 玩家活动边界收紧到 `x ±14.6 / z [-5, 14.9]`，以便贴近侧墙与后墙测试缩枪 / 依托。

## 已验证

- 本地服务器加载无脚本报错（临时注入 DOM 错误采集器；`browse.console` 在该扩展版本读不到任何条目，不能依赖）。
- 面板 32 个滑块 + 2 个开关、六组齐全；Tab/F1 显隐、A–F 手风琴、重置、数字框同步均正常。
- 通过临时调试桥（`window.postMessage` + `update()` 步进）验证：
  - ADS 100% 时红点居中，遥测真瞄点偏移约 0–2 px；
  - TAC-STANCE 枪身 35° Roll、激光命中靶标；
  - 开火扣弹、镜头 / 弹簧后坐、弹簧回弹正常；
  - 战术换弹保留余弹并补满；双击 R 转极速、余弹清零并在 1.35s 补满；
  - 后墙前 ADS 同时触发 BRACED + COMPRESSED（压缩比约 0.38）。
- **未自动验证**：Pointer Lock 在自动化 Chrome 中被浏览器拒绝（合成点击不是可信用户手势；`unadjustedMovement` 失败后的 fallback 也可能错过手势窗口），真实鼠标锁定 / 开火 / 拖滑块需要用户人工验收。

## 继续开发

- 运行 / 验证 / 部署：`README.md`。
- 手感调参闭环：面板 → **导出 JSON** → 写回 `window.WEAPON_CONFIG` → 本地验证 → commit（分支）→ 用户确认后再合并 `main` / push。
- 手感规范：两份 `guidelines/`；武器系统以 `hybrid-handling.md` 为准。
- 下一步建议：用户人工试玩 hybrid-handling，重点确认 hipfire 自由瞄准幅度、TAC 激光与移速、双击 R 时机、贴墙 / 依托触发距离；需要时调整默认参数或布局。

## 环境与坑

- Git 在本机 PATH 中；用户 `Sawaumi <sawaumi@foxmail.com>`。
- 浏览器任务用 Chrome 的 `browse` 扩展（本机已安装并配对）。`tools.browse.console` 采集为空，验证控制台错误时改用注入 DOM 日志的临时副本 + `document.getElementById('__errlog')`。
- Pointer Lock 需要真实用户手势；扩展合成的 click 会被拒绝，不要据此判断页面坏了。
- 后台标签页的 `requestAnimationFrame` 会被节流，遥测/定时器看起来“卡住”属正常；人工验收请保持标签页前台。
- 项目没有自动化测试；手感验收由用户人工完成。
- 页面运行时需要联网加载 unpkg CDN。

## 建议技能

- `diagnosing-bugs`：出现手感异常、性能回退或控制台报错时。
- `code-review`：合并 `hybrid-handling` 到 `main` 前。
- `writing-for-agents`：再修改 `AGENTS.md` / `README.md` 时。
- `handoff`：下次会话结束时。

## 不要重复

- 运行、调参、部署细节：`README.md`
- 基础手感需求：`guidelines/fps.md`
- 武器系统需求：`guidelines/hybrid-handling.md`
- agent 约束：`AGENTS.md`
