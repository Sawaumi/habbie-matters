# Target Range · WebGL FPS 手感原型

单文件 WebGL 第一人称射击手感 Demo：Source 风格移动、ADS、注入式后坐力 / 压枪博弈、二阶弹簧枪模、靶场命中反馈、程序化 Web Audio 与实时调参面板。

- 线上页面：https://sawaumi.github.io/repechage-recoil-experiment/
- 仓库：https://github.com/Sawaumi/repechage-recoil-experiment
- 手感规范：`guidelines/fps.md`

## 本地运行

无需安装依赖、无需构建。用任意静态服务器打开仓库根目录：

```bash
git clone https://github.com/Sawaumi/repechage-recoil-experiment.git
cd repechage-recoil-experiment
python -m http.server 8000
```

访问 http://localhost:8000/。也可以用 `npx serve .` 或编辑器的 Live Server。
页面运行时会从 unpkg 加载 three@0.160.0 与 lil-gui@0.19.2，需要联网。

## 操作

| 输入 | 动作 |
| :--- | :--- |
| 鼠标左键 | 按住全自动开火 |
| 鼠标右键 | 按住开镜（ADS） |
| W / A / S / D | 移动 |
| Ctrl / C | 按住下蹲 |
| ESC | 解锁鼠标，拖动右上角滑块调参 |

点击画面锁定鼠标。所有手感参数都在 `index.html` 顶部的 `DEFAULT_CONFIG`。

## 调参

1. ESC 解锁鼠标，拖动右上角面板滑块实时试手感。
2. 满意后点 **Copy Config JSON**。
3. 把 JSON 写回 `DEFAULT_CONFIG`（`CONFIG` 会自动从它克隆）。
4. 本地刷新确认，提交并 push。
5. 线上约 30 秒后自动更新。

面板改动只影响当前会话；不写回 `DEFAULT_CONFIG` 就不会成为默认值。

## 部署

GitHub Pages：`main` 分支 / 仓库根目录。

```bash
git add index.html
git commit -m "..."
git push origin main
```

构建状态在仓库 **Actions → pages-build-deployment**。新版本生效后如果仍看到旧页面，用 **Ctrl+F5** 强制刷新。

## Git 工作流

```bash
git pull --rebase          # 开始前同步
git switch -c feat/xxx     # 较大改动先开分支

git add index.html
git commit -m "..."
git push -u origin feat/xxx
```

分支验证通过后再合回 `main`；只有 `main` 会部署。
新设备上首次 push 需要 GitHub 认证：HTTPS 用 Git Credential Manager 或 PAT，或直接配置 SSH。

## 文件

```text
index.html            # 全部 HTML / CSS / JS（唯一需要修改的文件）
guidelines/fps.md     # 原始需求与手感规范
README.md             # 本文件
AGENTS.md             # 给 AI / 自动化 agent 的项目约束
handoff.final.md      # 当前阶段交接文档（新会话 / 新设备先读）
```

## 接手已有工作

新会话或新设备先读 `handoff.final.md`：它记录当前状态、环境差异和下一步；需要时再按本文件的运行/部署步骤操作、按 `guidelines/fps.md` 修改手感。

## 注意

- 仓库是公开的，不要提交密钥或个人配置。
- 页面依赖 unpkg CDN，离线无法运行。
- 重命名仓库会改变 Pages 地址，旧地址不会自动跳转。
