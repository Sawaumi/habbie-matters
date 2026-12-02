# AGENTS.md

单文件 WebGL FPS 手感原型。`index.html` 就是全部应用。

## 先读

- **手感规范**：`guidelines/fps.md`（基础移动 / 视角 / 场景 / 靶场）与 `guidelines/hybrid-handling.md`（Tacti-cade 武器系统：真瞄点、弹簧枪模、自由瞄准、战术侧瞄、依托 / 贴墙、双速换弹、调参面板）。改动对应系统前先读对应章节；两份规范各自是其行为的唯一权威。
- **运行 / 验证 / 部署**：`README.md`。执行本地服务器、发布或排查线上问题前，按其中步骤操作。
- **接手已有工作**：`handoff.final.md`。新会话或新设备继续开发前先读；本项目允许 handoff 提交进仓库（临时目录规则的明确例外），阶段结束时更新它。

## 不变量

- **单文件**：HTML、CSS、`<script type="module">` 全部在 `index.html`；不引入构建步骤、包管理器、本地静态资源或测试套件。three@0.160.0 通过 importmap 从 unpkg 加载，运行时需要联网。
- **默认值唯一来源**：`window.WEAPON_CONFIG` 是武器手感的唯一来源；`DEFAULT_WEAPON_CONFIG` 只是重置快照。调参面板直接读写 `WEAPON_CONFIG`，改动是**会话内**的；只有把 Export JSON 的结果写回顶层 `window.WEAPON_CONFIG` 才会持久化。基础移动 / FOV 参数在内部 `BASE` 对象中。
- **调参面板**：右上角原生 DOM 面板（`#tacticade-tuner-panel`），A–F 六组共 32 个滑块 + 2 个开关，全部参数都必须保持绑定。不要重新引入 lil-gui。
- **发布**：Pages 从 `main` 根目录构建，push 到 `main` 即上线（检查步骤见 README）。未经要求不要推送。
- **公开仓库**：绝不提交密钥、token 或个人凭据。

## 验证

改完后用 README 的本地服务器加载页面（不要用 `file://`），确认四项：

1. 浏览器控制台无报错；
2. canvas 正常渲染，枪模与靶场可见；
3. 调参面板 A–F 六组齐全（32 个滑块 + 2 个开关），Tab/F1 可显隐；
4. 受影响的交互（开火 / 换弹 / ADS / 战术侧瞄 / 移动等）符合规范。

项目没有自动化测试；手感验收由用户人工完成。
