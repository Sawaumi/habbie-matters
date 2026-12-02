# 任务指令：HTML/WebGL FPS 手感原型（第一阶段：移动、瞄准、开火与压枪博弈）

## 1. 任务目标与交付要求
开发一个单文件可运行的 WebGL 第一人称射击手感 Demo，风格定位为**“拟真风味的街机射击”**（内核街机高响应，表象拟真强反馈）。

- **本阶段必须实现**：Source 风格移动与下蹲、Pointer Lock 原始鼠标输入、腰射/开镜（ADS）平滑切换、Injected Recoil（注入式后坐力）压枪博弈系统、二阶阻尼弹簧枪模动画、靶场与命中反馈、基础 Web Audio 合成音效、全参数实时滑块调参面板。
- **本阶段明确不做**：换弹逻辑、弹药上限、弹壳抛壳物理、敌方 AI、复杂贴图加载（全部使用纯几何体 + 基础材质 + 程序化音效）。
- **交付要求**：仅输出完整可运行的单文件 `index.html`，**不需要编写任何自动化测试或执行验收流程**，所有手感验收与调参均由用户人工完成。

---

## 2. 技术栈与文件结构
- **输出文件**：单个独立 `index.html`（内联 CSS 与 `<script type="module">`），通过任意本地静态服务器（如 `npx serve` 或 `python -m http.server`）打开即可运行，无需构建工具。
- **依赖引入**：在 `<head>` 中使用 `importmap` 引入固定版本 CDN：

```html
<script type="importmap">
{
  "imports": {
    "three": "https://unpkg.com/three@0.160.0/build/three.module.js",
    "lil-gui": "https://unpkg.com/lil-gui@0.19.2/dist/lil-gui.esm.min.js"
  }
}
</script>
```

---

## 3. 全局配置对象（唯一数据源）
所有物理、手感与后坐力参数必须集中定义在 `CONFIG` 对象中，并保留一份深拷贝 `DEFAULT_CONFIG` 用于一键重置。严禁在逻辑代码中硬编码魔法数字。

```javascript
const DEFAULT_CONFIG = {
  move: {
    walkSpeed: 6.5,          // m/s
    crouchSpeed: 3.2,        // m/s
    adsSpeedMult: 0.65,      // 开镜移速倍率
    accel: 65.0,             // 起步加速度
    friction: 11.0,          // 地面摩擦力（高摩擦保证急停干脆）
    standHeight: 1.7,        // 站立相机高度
    crouchHeight: 1.1,       // 下蹲相机高度
    crouchLerpSpeed: 14.0,   // 下蹲过渡速度
    strafeTiltMax: 0.022,    // 左右平移相机 Z 轴倾斜弧度 (~1.25°)
    strafeTiltSpeed: 10.0
  },
  aim: {
    hipSensitivity: 0.0022,  // 基础鼠标灵敏度 (rad/px)
    hipFov: 75,
    adsFov: 52,
    adsLerpSpeed: 16.0       // 开镜速度
  },
  recoil: {
    rpm: 650,                // 射速 (发/分钟)
    firstShotMult: 1.8,      // 首发射击后坐力倍率
    verticalKick: 0.022,     // 单发垂直上跳 (rad)
    horizontalRange: 0.012,  // 单发水平随机偏移幅度 (rad)
    kickSnappiness: 28.0,    // 后坐力注入速度（越大越脆）
    recoveryDelay: 0.11,     // 停火后开始回正的延迟 (s)
    recoverySpeed: 10.0,     // 自动回正速度
    crouchMult: 0.72,        // 下蹲后坐力倍率
    adsMult: 0.85,           // 开镜后坐力倍率
    smoothingEnabled: true,  // 跟枪减抖总开关（false = 关闭机制）
    smoothingThreshold: 4.0, // 鼠标横向移动 px/帧 超过此值时触发跟枪减抖
    smoothingMult: 0.55      // 触发跟枪减抖时的水平后坐力倍率
  },
  viewmodel: {
    kickZ: 0.065,            // 开火枪身后坐位移 (m)
    kickRotX: 0.11,          // 开火枪口上扬角度 (rad)
    springStiffness: 260.0,  // 弹簧刚度
    springDamping: 18.0,     // 弹簧阻尼
    swayAmount: 0.0018,      // 甩枪惯性幅度
    swayMax: 0.04,           // 甩枪最大偏移
    bobFreq: 10.0,           // 步频晃动频率
    bobAmp: 0.012,           // 步频晃动幅度
    fovPunch: 0.6            // 开火瞬间 FOV 扩张度数
  }
};
const CONFIG = structuredClone(DEFAULT_CONFIG);
```

---

## 4. 核心模块实现规范

### 4.1 帧率安全与主循环
- 使用 `requestAnimationFrame`，每帧计算 `dt = Math.min((now - lastTime) / 1000, 0.05)`，**必须截断 `dt` 最大值为 `0.05`**，防止切屏后弹簧物理爆炸。

### 4.2 输入与相机层级（防万向节锁）
- **Pointer Lock**：点击画布区域时（注意：点击右上角调参面板时**不得**触发 Pointer Lock），调用 `renderer.domElement.requestPointerLock({ unadjustedMovement: true })`（若浏览器不支持选项参数则降级为无参调用）。
- **相机嵌套结构**：
  - `yawObject` (`THREE.Object3D`)：控制水平旋转 (`rotation.y`) 与玩家世界坐标 (`position.x, y, z`)。
  - `pitchObject` (`THREE.Object3D`，挂载于 `yawObject`)：控制俯仰旋转 (`rotation.x`，严格限制在 `[-Math.PI / 2 + 0.05, Math.PI / 2 - 0.05]`)。
  - `camera` (`THREE.PerspectiveCamera`，挂载于 `pitchObject`)：控制 `rotation.z`（平移微倾）与 `fov`（开镜缩放 + 开火 FOV Punch）。
  - `viewmodelRoot` (`THREE.Group`，挂载于 `camera`)：挂载程序化枪模。
- **焦距归一化灵敏度**：
  - `sens = CONFIG.aim.hipSensitivity * (Math.tan(THREE.MathUtils.degToRad(currentFov / 2)) / Math.tan(THREE.MathUtils.degToRad(CONFIG.aim.hipFov / 2)))`
- **按键映射**：
  - `W/A/S/D`：移动
  - `ControlLeft` 或 `KeyC`：按住下蹲
  - `鼠标左键`：按住全自动开火
  - `鼠标右键`：按住开镜（ADS，需屏蔽 `contextmenu` 默认菜单）
  - `ESC`：退出 Pointer Lock，直接拖拽页面右上角滑块调参

### 4.3 移动系统（Source 风格加速度 + 摩擦力）
- 每帧维护水平速度向量 `velocity (vx, vz)`：
  1. **施加摩擦力**：计算当前速率 `speed = Math.hypot(vx, vz)`，若 `speed > 0.001`，按 `drop = speed * CONFIG.move.friction * dt` 衰减速度。
  2. **施加加速度**：根据 WASD 输入与 `yawObject.rotation.y` 计算期望移动方向 `wishDir`，沿 `wishDir` 累加 `CONFIG.move.accel * dt`，并将总速率钳制在 `maxSpeed`（根据站立/下蹲及是否开镜动态计算）。
  3. **更新位置**：应用 `velocity * dt`，限制活动范围在靶场内（`x: [-14, 14]`, `z: [-5, 14]`）。
- **平滑下蹲**：`yawObject.position.y` 每帧向 `standHeight` 或 `crouchHeight` 指数插值 `1 - Math.exp(-CONFIG.move.crouchLerpSpeed * dt)`。
- **平移微倾**：根据局部左右输入（A 为 `+1`，D 为 `-1`），将 `camera.rotation.z` 平滑插值到 `strafeInput * CONFIG.move.strafeTiltMax`。

### 4.4 Injected Recoil（注入式后坐力与压枪博弈）
维护状态变量：`pendingPitch`, `pendingYaw`, `accumulatedPitch`, `shotCount`, `timeSinceLastShot`, `fireCooldown`。

1. **触发开火（按住左键且 `fireCooldown <= 0`）**：
   - `fireCooldown = 60 / CONFIG.recoil.rpm`
   - `timeSinceLastShot = 0`
   - `shotCount++`
   - `mult = (shotCount === 1 ? CONFIG.recoil.firstShotMult : 1.0) * (isCrouching ? CONFIG.recoil.crouchMult : 1.0) * (isAds ? CONFIG.recoil.adsMult : 1.0)`
   - **跟枪减抖（Recoil Smoothing）**：仅当 `CONFIG.recoil.smoothingEnabled` 为 `true` 时生效；若当前帧 `Math.abs(frameMouseDX) > CONFIG.recoil.smoothingThreshold`，水平后坐力额外乘以 `CONFIG.recoil.smoothingMult`。开关为 `false` 时恢复原始水平抖动，便于 A/B 对比。
   - 累加待注入脉冲：
     - `pendingPitch += CONFIG.recoil.verticalKick * mult`
     - `pendingYaw += (Math.random() * 2 - 1) * CONFIG.recoil.horizontalRange * mult * hSmoothMult`
   - 同时向枪模弹簧注入冲击力（见 4.5）并执行 Hitscan 射线检测（见 4.6）。

2. **每帧更新（严格按此顺序）**：
   - **玩家输入**：将本帧鼠标位移 `mouseDeltaY`（向上为正，向下压枪为负）和 `mouseDeltaX` 直接加到 `pitchObject.rotation.x` 和 `yawObject.rotation.y`。
   - **压枪抵消（防压过头核心）**：
     ```javascript
     if (mouseDeltaY < 0 && accumulatedPitch > 0) {
       accumulatedPitch = Math.max(0, accumulatedPitch + mouseDeltaY);
     }
     ```
   - **注入阶段**：
     ```javascript
     const injectAlpha = 1 - Math.exp(-CONFIG.recoil.kickSnappiness * dt);
     if (Math.abs(pendingPitch) > 1e-5 || Math.abs(pendingYaw) > 1e-5) {
       const stepP = pendingPitch * injectAlpha;
       const stepY = pendingYaw * injectAlpha;
       pitchObject.rotation.x += stepP;
       yawObject.rotation.y += stepY;
       accumulatedPitch += stepP;
       pendingPitch -= stepP;
       pendingYaw -= stepY;
     }
     ```
   - **自动回正阶段**：当未按住左键且 `timeSinceLastShot > CONFIG.recoil.recoveryDelay` 时：
     - 重置 `shotCount = 0`。
     - 若 `accumulatedPitch > 1e-5`，按 `recoverStep = accumulatedPitch * (1 - Math.exp(-CONFIG.recoil.recoverySpeed * dt))` 扣除 `pitchObject.rotation.x` 与 `accumulatedPitch`。

### 4.5 程序化枪模与二阶阻尼弹簧
- **二阶阻尼弹簧类（`SpringDamper`）**：
  ```javascript
  class SpringDamper {
    constructor() { this.value = 0; this.velocity = 0; }
    impulse(force) { this.velocity += force; }
    update(dt, stiffness, damping) {
      const accel = -stiffness * this.value - damping * this.velocity;
      this.velocity += accel * dt;
      this.value += this.velocity * dt;
      return this.value;
    }
  }
  ```
- **几何枪模搭建**（挂载于 `viewmodelRoot`）：
  - 使用深灰/哑光黑 `MeshStandardMaterial` 组合：机匣、枪管、护木、弹匣。
  - **顶部红点瞄具**：底座 + 镜框 + 正中央发光红点（`MeshBasicMaterial({ color: 0xff2222 })`）。
  - **对齐要求**：定义腰射位置 `hipPos = (0.22, -0.22, -0.45)`，开镜位置 `adsPos = (0.0, -0.145, -0.32)`，**必须精确校准 `adsPos.y`，使开镜时红点中心严格重合屏幕正中心 `(0, 0)`**。
- **叠加动画**：
  - **开火冲击**：开火时对 `springZ` 施加 `CONFIG.viewmodel.kickZ * 25`，对 `springRotX` 施加 `CONFIG.viewmodel.kickRotX * 25`，并触发 `fovPunch`。
  - **甩枪惯性（Sway）**：根据 `frameMouseDX / DY` 反向微调枪模 `position.x / y` 并平滑回正，开镜时幅度衰减为 `0.25x`。
  - **步频晃动（Bob）**：移动时使用 Lissajous 曲线（`x = cos(t) * amp`, `y = abs(sin(t)) * amp`），开镜时幅度衰减为 `0.15x`。

### 4.6 靶场场景、射线命中与视觉反馈
- **场景构建**：
  - 地面：30m × 30m 网格地板（Canvas 动态生成带格线纹理）。
  - 靶墙与距离标线：在 `z = -10, -20, -30` 处设置 5 个静态靶标（每个靶标由 `Body` 躯干方块 + `Head` 头部方块组成，使用 `userData = { isTarget: true, isHead: boolean }` 区分）。
  - 灯光：半球光 + 方向光 + 枪口 `PointLight`（开火时点亮 1 帧后熄灭）。
- **Hitscan 射线检测（开镜尊重瞄点）**：
  - 保留枪模顶部红点网格的引用 `reticleDot`，以及当前开镜平滑过渡进度 `adsT`（范围 `0.0` 到 `1.0`）。
  - 开火瞬间，先执行 `camera.updateMatrixWorld(true)`，防止矩阵滞后导致 1 帧偏差。
  - 计算射线目标 NDC 坐标：
    ```javascript
    const rayTarget = new THREE.Vector2(0, 0);
    if (adsT > 0.01) {
      const reticleWorldPos = new THREE.Vector3();
      reticleDot.updateWorldMatrix(true, false);
      reticleDot.getWorldPosition(reticleWorldPos);
      reticleWorldPos.project(camera); // 投影为 NDC 坐标 [-1, 1]
      rayTarget.x = THREE.MathUtils.lerp(0, reticleWorldPos.x, adsT);
      rayTarget.y = THREE.MathUtils.lerp(0, reticleWorldPos.y, adsT);
    }
    raycaster.setFromCamera(rayTarget, camera);
    ```
  - **效果要求**：开镜状态下移动（触发 Bob 晃动）、转视角（触发 Sway 惯性）或连射（触发枪模弹簧跳动）时，子弹弹孔必须精准落在红点当前指向的位置，而非强行锁死在屏幕几何中心。
  - **命中靶标**：靶标受击瞬间闪白（`emissive` 设为白色，80ms 后恢复）；触发 UI Hitmarker（躯干白色，爆头红色且略大，持续 120ms）。
  - **弹孔标记**：在射线交点沿法线微偏移 `0.005m` 生成黑色小圆点（对象池循环复用最多 60 个弹孔 Mesh）。
- **HUD（纯 HTML/CSS 覆盖层）**：
  - 动态十字准星：4 条短线，根据 `accumulatedPitch` 与移动速度动态外扩；开镜（ADS）时平滑淡出（`opacity: 0`）。
  - 中心 Hitmarker：X 形短线，默认隐藏，命中时闪现。
  - 左下角极简状态提示：显示当前姿态（`STAND` / `CROUCH`）、瞄准状态（`HIP` / `ADS`）以及按键说明。

### 4.7 纯 Web Audio API 程序化音效
在首次用户点击锁定鼠标时初始化 `AudioContext`，严禁依赖外部音频文件：
1. **枪声（双层合成）**：
   - **低频冲击（Thump）**：正弦波振荡器，频率在 `0.06s` 内从 `150Hz` 指数衰减至 `40Hz`，音量快速衰减。
   - **高频脆响（Crack）**：白噪声 Buffer 通过带通滤波器（`1200Hz`, `Q=1.2`），持续 `0.09s` 快速衰减。
2. **命中音效**：
   - 普通命中：`1800Hz` 正弦波短脉冲（`0.04s`）。
   - 爆头命中：`2600Hz` + `3200Hz` 叠加清脆短音（`0.07s`）。

---

## 5. 页面实时滑块调参面板（`lil-gui` 严格规范）
在页面右上角初始化 `new GUI({ title: '手感调参面板 (ESC解锁调节)', width: 320 })`，并阻止其容器的点击事件冒泡到画布。

**必须按以下精确范围绑定全部滑块，且所有修改实时生效：**

### 文件夹 1：`Recoil (压枪博弈)`（默认展开 `open()`）
| 参数名 | 显示名称 | min | max | step |
| :--- | :--- | :---: | :---: | :---: |
| `rpm` | 射速 (RPM) | 200 | 1200 | 10 |
| `firstShotMult` | 首发射击倍率 | 1.0 | 3.0 | 0.05 |
| `verticalKick` | 垂直后坐力 | 0.005 | 0.06 | 0.001 |
| `horizontalRange` | 水平随机抖动 | 0.0 | 0.04 | 0.001 |
| `kickSnappiness` | 注入脆度 | 5.0 | 60.0 | 1.0 |
| `recoveryDelay` | 回正延迟 (s) | 0.0 | 0.4 | 0.01 |
| `recoverySpeed` | 回正速度 | 1.0 | 25.0 | 0.5 |
| `crouchMult` | 下蹲减后坐倍率 | 0.3 | 1.0 | 0.02 |
| `adsMult` | 开镜减后坐倍率 | 0.3 | 1.0 | 0.02 |
| `smoothingEnabled` | 启用跟枪减抖 | — | — | 复选框 |
| `smoothingThreshold` | 跟枪减抖阈值 | 0.0 | 15.0 | 0.5 |
| `smoothingMult` | 跟枪减抖倍率 | 0.2 | 1.0 | 0.05 |

> `smoothingEnabled` 是布尔复选框（`fRecoil.add(CONFIG.recoil, 'smoothingEnabled')`），不占用滑块数量；四个文件夹仍为 28 个滑块。

### 文件夹 2：`Viewmodel (枪模弹簧与反馈)`（默认展开 `open()`）
| 参数名 | 显示名称 | min | max | step |
| :--- | :--- | :---: | :---: | :---: |
| `kickZ` | 枪身后坐位移 | 0.0 | 0.15 | 0.005 |
| `kickRotX` | 枪口上扬角度 | 0.0 | 0.3 | 0.005 |
| `springStiffness` | 弹簧刚度 | 50 | 600 | 10 |
| `springDamping` | 弹簧阻尼 | 5 | 40 | 1 |
| `swayAmount` | 甩枪惯性 | 0.0 | 0.005 | 0.0002 |
| `bobAmp` | 步频晃动幅度 | 0.0 | 0.03 | 0.001 |
| `fovPunch` | 开火FOV扩张 | 0.0 | 3.0 | 0.1 |

### 文件夹 3：`Move (移动与身法)`（默认折叠 `close()`）
| 参数名 | 显示名称 | min | max | step |
| :--- | :--- | :---: | :---: | :---: |
| `walkSpeed` | 站立移速 | 3.0 | 12.0 | 0.5 |
| `crouchSpeed` | 下蹲移速 | 1.5 | 6.0 | 0.2 |
| `adsSpeedMult` | 开镜移速倍率 | 0.3 | 1.0 | 0.05 |
| `accel` | 起步加速度 | 20 | 120 | 5 |
| `friction` | 地面摩擦力 | 2.0 | 20.0 | 0.5 |
| `strafeTiltMax` | 平移微倾幅度 | 0.0 | 0.06 | 0.002 |

### 文件夹 4：`Aim (瞄准与视角)`（默认折叠 `close()`）
| 参数名 | 显示名称 | min | max | step |
| :--- | :--- | :---: | :---: | :---: |
| `hipSensitivity` | 鼠标灵敏度 | 0.0005 | 0.006 | 0.0001 |
| `hipFov` | 腰射 FOV | 60 | 110 | 1 |
| `adsFov` | 开镜 FOV | 30 | 75 | 1 |
| `adsLerpSpeed` | 开镜速度 | 5.0 | 30.0 | 1.0 |

### 面板底部快捷操作按钮（必须实现）
1. **重置全部参数（`Reset Defaults`）**：将 `DEFAULT_CONFIG` 的值重新写回 `CONFIG`，并遍历所有 GUI Controller 调用 `.updateDisplay()` 刷新滑块位置。
2. **复制当前参数（`Copy Config JSON`）**：将 `JSON.stringify(CONFIG, null, 2)` 写入剪贴板，方便用户调出满意手感后直接保存参数。