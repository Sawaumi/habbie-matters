# Handoff — repechage-recoil-experiment

> 本项目保留的 handoff 文档。用户明确批准：作为“handoff 只放临时目录”规则的例外，提交进仓库。

- 日期：2026-12-02
- 仓库：https://github.com/Sawaumi/repechage-recoil-experiment（public）
- 本机开发路径：`D:\opencode\htmlrp`（新设备 clone 后路径不同）
- 分支：`main`
- 项目状态（截至本文件编写）：`main` 已推送 `3b064f9`；本 handoff 作为其后的提交加入。
- 线上：https://sawaumi.github.io/repechage-recoil-experiment/ （GitHub Pages：`main` / 根目录）
- 规范：`guidelines/fps.md`
- 项目文档：`README.md`、`AGENTS.md`

## 当前状态

- 单文件 WebGL FPS 手感原型：`index.html` 包含全部 HTML/CSS/JS，无构建、无 npm 依赖；three@0.160.0 与 lil-gui@0.19.2 通过 importmap 从 unpkg 加载。
- Pages 已部署；本会话实测构建约 28–38 秒。仓库曾从 `habbie-matters` 改名为 `repechage-recoil-experiment`，旧 Pages 地址已 404。
- 仓库已按用户确认改为 **public**（免费账户的私有仓库无法使用 Pages）。
- 默认手感参数已更新为用户调好的 JSON（提交 `7f5dba3`，具体值见 `index.html` 的 `DEFAULT_CONFIG`）。
- 修复过 lil-gui 滑块黏鼠标问题：不要对 `mouseup` 做 `stopPropagation`（lil-gui 依赖 window 上的 mouseup 结束拖拽）。
- 已新增 `README.md` / `AGENTS.md`（提交 `3b064f9`），Pages 已重新构建成功。

## 继续开发

- 运行、验证、部署步骤：`README.md`。
- 手感规范：`guidelines/fps.md`；改移动/ADS/后坐力/枪模/HUD/音效前先读对应章节。
- 调参闭环：滑块 → **Copy Config JSON** → 写回 `DEFAULT_CONFIG` → 本地验证 → commit → push `main`（约 30 秒自动部署）。
- 仓库公开，不要提交密钥。

## 环境与坑

- 本机 shell 里 Git 不一定在 PATH：完整路径 `C:\Program Files\Git\cmd\git.exe`；Git Credential Manager 已缓存 GitHub 凭据。
- 用户偏好：浏览器任务优先用 Chrome 的 `opencode browse` 扩展；先查 `tools.browse.status`，若 `paired-offline` 请用户打开 Chrome 并启用扩展，不要退回应用内浏览器。该规则在本机全局 `%USERPROFILE%\.config\opencode\AGENTS.md`，新设备需自建。
- 项目没有自动化测试；手感验收由用户人工完成。
- 页面运行时需要联网加载 unpkg CDN。

## 建议技能

- `diagnosing-bugs`：出现手感异常、性能回退或控制台报错时。
- `code-review`：合并较大改动前。
- `writing-for-agents`：再修改 `AGENTS.md` / `README.md` 时。
- `handoff`：下次会话结束时。

## 不要重复

- 运行、调参、部署细节：`README.md`
- 手感需求：`guidelines/fps.md`
- agent 约束：`AGENTS.md`
