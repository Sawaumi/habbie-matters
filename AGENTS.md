# AGENTS.md

单文件 WebGL FPS 手感原型。`index.html` 就是全部应用。

## 先读

- **手感规范**：`guidelines/fps.md`。改动移动、ADS、后坐力、枪模、HUD、场景、音效或调参面板前，先读对应章节；它是这些行为的唯一权威。
- **运行 / 验证 / 部署**：`README.md`。执行本地服务器、发布或排查线上问题前，按其中步骤操作。

## 不变量

- **单文件**：HTML、CSS、`<script type="module">` 全部在 `index.html`；不引入构建步骤、包管理器、本地静态资源或测试套件。three@0.160.0 与 lil-gui@0.19.2 通过 importmap 从 unpkg 加载，运行时需要联网。
- **默认值唯一来源**：`DEFAULT_CONFIG` 是手感的唯一来源；`CONFIG` 只是运行时克隆。面板改动是**会话内**的，只有把 Copy Config JSON 的结果写回 `DEFAULT_CONFIG` 才会持久化。
- **发布**：Pages 从 `main` 根目录构建，push 到 `main` 即上线（检查步骤见 README）。未经要求不要推送。
- **公开仓库**：绝不提交密钥、token 或个人凭据。

## 验证

改完后用 README 的本地服务器加载页面（不要用 `file://`），确认四项：

1. 浏览器控制台无报错；
2. canvas 正常渲染，枪模与靶场可见；
3. 调参面板 28 个滑块齐全；
4. 受影响的交互（开火 / 后坐力 / ADS / 移动等）符合规范。

项目没有自动化测试；手感验收由用户人工完成。
