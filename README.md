# Target Range · WebGL FPS 手感原型

单文件 WebGL 第一人称射击手感 Demo：Source 风格移动、真瞄点弹道、COD 式弹簧枪模、腰射微死区自由瞄准、战术侧瞄、贴墙缩枪 / 掩体依托、快慢双速换弹、靶场命中反馈、程序化 Web Audio 与原生实时调参面板。

- 线上页面：https://sawaumi.github.io/repechage-recoil-experiment/
- 仓库：https://github.com/Sawaumi/repechage-recoil-experiment
- 手感规范：`guidelines/fps.md`（基础）与 `guidelines/hybrid-handling.md`（武器系统）

## 本地运行

无需安装依赖、无需构建。用任意静态服务器打开仓库根目录：

```bash
git clone https://github.com/Sawaumi/repechage-recoil-experiment.git
cd repechage-recoil-experiment
python -m http.server 8000
```

访问 http://localhost:8000/。也可以用 `npx serve .` 或编辑器的 Live Server。
页面运行时会从 unpkg 加载 three@0.160.0，需要联网。

## 操作

| 输入 | 动作 |
| :--- | :--- |
| 鼠标左键 | 按住全自动开火 |
| 鼠标右键 | 按住开镜（ADS） |
| 开镜时按 V | 切换战术侧瞄（TAC-STANCE，出现激光） |
| R | 战术换弹（保留余弹） |
| R 连按两次 | 极速换弹（丢弃余弹，1.6x 动画） |
| W / A / S / D | 移动 |
| Ctrl / C | 按住下蹲 |
| Tab / F1 | 显示 / 隐藏调参面板与遥测 |
| Alt 或点击面板 | 释放鼠标（平时点击画面锁定） |

点击画面锁定鼠标。武器参数在 `index.html` 顶部的 `window.WEAPON_CONFIG`。

## 调参

1. ESC / Alt 解锁鼠标，或直接按 Tab 打开面板；右上角 A–F 六个分组可折叠。
2. 拖动滑块或直接输入数字，3D 场景与弹道立即生效（无需刷新）。
3. 满意后点 **导出 JSON**。
4. 把 JSON 写回顶层 `window.WEAPON_CONFIG`（`DEFAULT_WEAPON_CONFIG` 是重置快照）。
5. 本地刷新确认，提交并 push。
6. 线上约 30 秒后自动更新。

面板改动只影响当前会话；不写回 `window.WEAPON_CONFIG` 就不会成为默认值。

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
index.html                    # 全部 HTML / CSS / JS（唯一需要修改的文件）
guidelines/fps.md             # 基础移动 / 视角 / 靶场规范
guidelines/hybrid-handling.md # Tacti-cade 武器系统规范
README.md                     # 本文件
AGENTS.md                     # 给 AI / 自动化 agent 的项目约束
handoff.final.md              # 当前阶段交接文档（新会话 / 新设备先读）
```

## 上手顺序

新会话或新设备先读 `handoff.final.md`：它记录当前状态、环境差异和下一步；需要时再按本文件的运行/部署步骤操作、按 `guidelines/` 修改手感。

## 注意

- 仓库是公开的，不要提交密钥或个人配置。
- 页面依赖 unpkg CDN，离线无法运行。
- 重命名仓库会改变 Pages 地址，旧地址不会自动跳转。
