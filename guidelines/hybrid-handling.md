# 开发任务指令：HTML5 FPS“战术街机（Tacti-cade）”手感系统与实时调参面板

## 1. 任务目标与开发原则
基于现有的 HTML5/WebGL (Three.js 或原生 Canvas/WebGL) 第一人称射击原型，重构武器操控与弹道底层，融合**现代 COD 的高频弹簧打击感**与**《叛乱：沙漠风暴》的物理真瞄点交互**。
* **执行原则**：严格按照本文档定义的数学公式、状态机流转、参数数据结构及 UI 布局直接编写代码，**不得省略任何参数项**，确保所有核心手感变量均可通过右上角实时折叠调试面板（GUI）进行滑块动态调节，且修改后立即生效（无需刷新页面）。
* **核心手感准则**：**摄像机旋转 100% 零延迟跟手，枪模（Viewmodel）100% 物理弹簧驱动，子弹落点 100% 严格遵循 3D 枪管/红点当前朝向（真瞄点判定）**。

---

## 2. 全局可调参数配置对象（`WEAPON_CONFIG`）
请在代码顶层定义全局响应式配置对象 `window.WEAPON_CONFIG`，所有物理计算与渲染逻辑必须直接读取此对象的实时值。

```javascript
window.WEAPON_CONFIG = {
  // === 模块 A：核心判定与姿态 ===
  ballistics: {
    trueSightMode: true,          // [Boolean] true: 严格沿枪管/红点射线发射; false: 强制屏幕中心发射（用于对比测试）
    baseSpreadAngle: 0.05,        // [Float, 0.0 ~ 2.0, step: 0.01] 基础物理散布角度（度）
    adsTime: 0.18,                // [Float, 0.05 ~ 0.60, step: 0.01] 开镜过渡总耗时（秒）
    tacStanceMoveMult: 0.90,      // [Float, 0.50 ~ 1.00, step: 0.05] 战术侧瞄（Tac-Stance）移动速度倍率
    adsMoveMult: 0.72             // [Float, 0.40 ~ 1.00, step: 0.05] 正常开镜（ADS）移动速度倍率
  },

  // === 模块 B：枪模弹簧阻尼系统 (Spring-Damper Viewmodel) ===
  viewmodelSpring: {
    stiffness: 280.0,             // [Float, 50.0 ~ 600.0, step: 5.0] 弹簧刚度 (k)，决定回弹速度
    damping: 22.0,                // [Float, 5.0 ~ 60.0, step: 0.5] 阻尼系数 (c)，决定震荡收敛快慢
    mass: 1.0,                    // [Float, 0.2 ~ 3.0, step: 0.1] 枪模虚拟质量 (m)
    kickbackZ: 0.045,             // [Float, 0.005 ~ 0.15, step: 0.005] 单发 Z 轴后座位移冲量（米）
    pitchKick: 2.2,               // [Float, 0.0 ~ 8.0, step: 0.1] 单发枪口上跳角速度冲量（度/秒）
    yawJitter: 1.4,               // [Float, 0.0 ~ 6.0, step: 0.1] 单发水平随机抖动冲量（度/秒）
    rollShake: 3.5                // [Float, 0.0 ~ 12.0, step: 0.5] COD式高频手腕滚转震颤冲量（度/秒）
  },

  // === 模块 C：镜头后坐力拆分 (Camera Recoil) ===
  cameraRecoil: {
    weightRatio: 0.30,            // [Float, 0.0 ~ 1.0, step: 0.05] 后坐力分配给摄像机的权重（0.3即30%镜头+70%枪模）
    verticalKick: 0.65,           // [Float, 0.0 ~ 3.0, step: 0.05] 单发镜头上抬角度（度）
    horizontalMax: 0.35,          // [Float, 0.0 ~ 2.0, step: 0.05] 单发镜头左右随机偏移上限（度）
    recoverySpeed: 8.0,           // [Float, 1.0 ~ 25.0, step: 0.5] 停火后镜头自动回正速度
    bracingRecoilMult: 0.50       // [Float, 0.1 ~ 1.0, step: 0.05] 掩体无感依托（Bracing）时的后坐力乘数
  },

  // === 模块 D：腰射微死区自由瞄准 (Micro Free-Aim) ===
  freeAim: {
    enabled: true,                // [Boolean] 是否启用腰射微死区
    hipfireMaxAngle: 4.0,         // [Float, 0.0 ~ 12.0, step: 0.5] 腰射自由瞄准最大偏转死区角度（度）
    tacStanceMaxAngle: 2.0,       // [Float, 0.0 ~ 8.0, step: 0.5] 战术侧瞄死区角度（度）
    adsMaxAngle: 0.0,             // [Float, 0.0 ~ 3.0, step: 0.1] 正常开镜死区角度（默认0锁定中心）
    mouseFollowSensitivity: 0.15, // [Float, 0.01 ~ 0.50, step: 0.01] 枪口在死区内随鼠标先行的灵敏度系数
    returnSpringSpeed: 12.0       // [Float, 1.0 ~ 30.0, step: 1.0] 停止转动鼠标后死区回中速度
  },

  // === 模块 E：移动摆动与墙体碰撞缩回 ===
  motionAndCollision: {
    walkBobFreq: 10.5,            // [Float, 2.0 ~ 20.0, step: 0.5] 行走 8 字摆动频率
    walkBobAmpHip: 0.018,         // [Float, 0.0 ~ 0.05, step: 0.002] 腰射行走摆动幅度（米）
    walkBobAmpAds: 0.003,         // [Float, 0.0 ~ 0.02, step: 0.001] 开镜行走摆动幅度（米）
    adsSwayReduction: 0.15,       // [Float, 0.0 ~ 1.0, step: 0.05] 开镜状态下惯性晃动保留比例
    barrelLength: 0.65,           // [Float, 0.2 ~ 1.5, step: 0.05] 枪管物理检测长度（米）
    wallPushbackMax: 0.35         // [Float, 0.1 ~ 0.6, step: 0.02] 贴墙时枪模最大向后缩回距离（米）
  },

  // === 模块 F：战术动作机制（双速换弹与射击） ===
  mechanics: {
    fireRateRPM: 720,             // [Int, 200 ~ 1200, step: 10] 武器射速（发/分钟）
    magCapacity: 30,              // [Int, 10 ~ 100, step: 1] 弹匣容量
    tacticalReloadTime: 2.1,      // [Float, 0.8 ~ 4.0, step: 0.1] 单击 R 战术保留换弹耗时（秒）
    fastReloadTime: 1.35,         // [Float, 0.5 ~ 3.0, step: 0.05] 双击 R 甩匣极速换弹耗时（秒）
    doubleTapWindow: 0.28         // [Float, 0.15 ~ 0.50, step: 0.01] 判定双击 R 的时间窗口（秒）
  }
};
```

---

## 3. 核心系统算法与逻辑实现规范

### 3.1 二阶弹簧阻尼系统（`Spring3D` 类）
用于驱动枪模的位置偏移（`posSpring`）与旋转偏移（`rotSpring`），严禁使用简单的线性插值（`lerp`）。每帧（`dt` 限制最大为 `0.05s` 防止切屏爆炸）执行以下物理积分：
$$\vec{F} = -k \cdot (\vec{x} - \vec{x}_{target}) - c \cdot \vec{v}$$
$$\vec{a} = \frac{\vec{F}}{m}, \quad \vec{v} \leftarrow \vec{v} + \vec{a} \cdot dt, \quad \vec{x} \leftarrow \vec{x} + \vec{v} \cdot dt$$
* **开火脉冲注入（`applyRecoilImpulse`）**：
  每次击发时，直接向 `posSpring.velocity` 和 `rotSpring.velocity` 叠加瞬时速度：
  * `posSpring.velocity.z += WEAPON_CONFIG.viewmodelSpring.kickbackZ * 60`
  * `rotSpring.velocity.x += WEAPON_CONFIG.viewmodelSpring.pitchKick * (Math.PI / 180) * 60`
  * `rotSpring.velocity.y += (Math.random() * 2 - 1) * WEAPON_CONFIG.viewmodelSpring.yawJitter * (Math.PI / 180) * 60`
  * `rotSpring.velocity.z += (Math.random() > 0.5 ? 1 : -1) * WEAPON_CONFIG.viewmodelSpring.rollShake * (Math.PI / 180) * 60`

### 3.2 瞄准状态机（`AimStateMachine`）
支持三种核心持枪姿态，平滑过渡权重 `adsBlend`（0.0 = 腰射，1.0 = 完全开镜）与 `tacBlend`（0.0 = 正常，1.0 = 侧瞄）：
1. **腰射（`HIPFIRE`）**：默认状态，启用 `freeAim.hipfireMaxAngle` 死区，启用完整 `walkBobAmpHip`。
2. **精确开镜（`ADS`）**：按住/切换 `鼠标右键` 进入。过渡时间由 `ballistics.adsTime` 控制；将枪模准星对齐摄像机中心轴；自由瞄准死区角度收敛至 `freeAim.adsMaxAngle`（默认 `0°`）。
3. **战术侧瞄（`TAC_STANCE`）**：在开镜状态下按 `V` 键（或 `C` 键）切换。枪模向左侧倾斜 `35°`（Z轴 Roll）并向右下方偏移，移速保持 `ballistics.tacStanceMoveMult`，开启可见绿色/红色激光射线（从枪管侧边发射至碰撞点），死区收敛至 `freeAim.tacStanceMaxAngle`。

### 3.3 腰射微死区自由瞄准（Micro Free-Aim）
* 维护二维偏转角 `freeAimOffset = { yaw: 0, pitch: 0 }`。
* 鼠标移动产生增量 `(deltaX, deltaY)` 时：
  1. 摄像机立即旋转（100% 街机零延迟）。
  2. 同时累加 `freeAimOffset.yaw -= deltaX * mouseFollowSensitivity`、`freeAimOffset.pitch -= deltaY * mouseFollowSensitivity`。
  3. 使用圆形钳制（Clamp）将 `freeAimOffset` 限制在当前姿态对应的 `maxAngle` 半径内。
  4. 将 `freeAimOffset` 叠加到枪模的局部旋转（`viewmodel.rotation`）上。

### 3.4 真瞄点弹道发射（True-Sight Raycast）
每次开火判定命中时：
* **若 `WEAPON_CONFIG.ballistics.trueSightMode === true`**：
  1. 获取枪口骨骼（`MuzzlePoint`）的**世界坐标**作为射线起点 `rayOrigin`。
  2. 获取枪口骨骼的**世界前向向量**（已包含弹簧后坐力上跳、行走 8 字摆动、微死区偏移以及墙体缩回旋转），叠加 `baseSpreadAngle` 锥形随机微扰，作为射线方向 `rayDirection`。
  3. 在屏幕空间投影 `MuzzlePoint + forward * 100m` 的坐标，用于在调试 UI 中绘制实时“真实弹道预测点”。
* **若 `trueSightMode === false`**：强制从摄像机中心发射射线（保留给开发者一键对比传统街机手感）。

### 3.5 环境交互机制（自动实现）
1. **枪管墙体碰撞缩回（Weapon Compression）**：每帧从摄像机中心向前发射一条长度为 `motionAndCollision.barrelLength` 的短射线。若检测到障碍物距离 `d < barrelLength`，计算穿透比例 `ratio = 1 - (d / barrelLength)`，将枪模沿局部 Z 轴向后平移 `ratio * wallPushbackMax`，同时向上抬起枪口（模拟贴墙抵腰姿态），子弹依然严格沿当前倾斜后的枪口方向射出。
2. **无感掩体依托（Seamless Bracing）**：从玩家胸口高度向前下方 `30°` 发射探测射线（长度 `0.8m`）。若击中掩体表面且玩家处于 `ADS` 状态，自动激活 `isBraced = true`：枪模微幅倾斜贴靠，所有后坐力脉冲乘以 `cameraRecoil.bracingRecoilMult`，并在屏幕准星旁显示小图标提示 `[BRACED]`。
3. **快慢双速换弹（Dual-Speed Reload）**：
   * 监听 `R` 键按下时间戳：若距上次按下 `R` 小于 `mechanics.doubleTapWindow`，立即打断当前战术换弹，切换为**极速甩匣换弹**（耗时 `fastReloadTime`，动画播放速度加快 `1.6x`，弹匣内原有剩余子弹直接清零丢弃）。
   * 若超过时间窗口未触发第二次按键，则执行**战术保留换弹**（耗时 `tacticalReloadTime`，保留剩余子弹补满至 `magCapacity`）。

---

## 4. 实时滑块调参面板（UI/UX 规范）

必须在页面右上角注入一个独立的 HTML/CSS 浮动调参面板（`#tacticade-tuner-panel`），**禁止依赖外部未引入的 CDN 库**，直接使用原生 DOM + CSS 构建。

### 4.1 面板结构与交互要求
1. **顶部标题栏**：显示 `TACTI-CADE TUNER v1.0`，右侧配备 `[收起/展开 (Tab)]` 折叠按钮、`[重置默认]` 按钮、以及 `[导出 JSON 配置]` 按钮（点击后将当前 `WEAPON_CONFIG` 复制到剪贴板并弹出 Toast 提示）。
2. **分组折叠手风琴（Accordion）**：严格按照第 2 节的 `A ~ F` 六个模块划分为 6 个可折叠分组。
3. **滑块控件标准模板**：每个数值参数必须包含：
   * 参数中文名 + 英文键名提示
   * `<input type="range">` 滑块（严格匹配第 2 节注释中的 `min`、`max`、`step`）
   * 同步更新的 `<input type="number">` 精确数值输入框（支持键盘直接输入数字微调）
4. **鼠标焦点管理**：
   * 当调参面板处于**展开**状态且用户按住 `Alt` 键或点击面板时，自动释放 PointerLock（解锁鼠标指针），方便拖动滑块；点击画布区域时重新锁定 PointerLock 恢复第一人称操作。
   * 绑定快捷键 `F1` 或 `Tab` 一键切换调参面板的显示/隐藏。

### 4.2 实时遥测 HUD（Telemetries Overlay）
在屏幕左上角渲染一个半透明的实时数据监控框（可随面板一并隐藏），以 60fps 刷新显示以下 5 项核心指标，用于验证手感调校效果：
* **当前姿态（Stance）**：`HIPFIRE` / `ADS (100%)` / `TAC-STANCE`
* **环境交互（Context）**：`FREE` / `BRACED (依托减后坐)` / `COMPRESSED (贴墙缩回)`
* **真瞄点偏移量（Sight Offset）**：显示当前枪口实际指向与屏幕正中心的像素偏差距离（`ΔX px, ΔY px`）
* **弹簧实时速度（Spring Vel）**：显示当前枪模弹簧的角速度模长，直观观测回弹收敛速度
* **弹药与换弹状态（Ammo / Reload）**：如 `24 / 30 [READY]` 或 `[FAST RELOADING... 0.8s]`

---

## 5. 执行交付验收清单
本地模型在完成代码编写后，必须逐项自检确保满足以下条件：
- [ ] `WEAPON_CONFIG` 中所有 27 个参数均已绑定至 HTML 滑块与数字框，拖动任一滑块时，3D 场景中的枪模弹簧、死区、射速、后坐力及射线落点**无需刷新即刻改变**。
- [ ] 开启 `trueSightMode` 时，在移动晃动、腰射微死区偏转、开镜过渡期、连发后坐力上跳以及贴墙枪管缩回状态下开火，**弹孔贴花（Decal）与曳光弹（Tracer）100% 精准落在枪口/红点当前指向的世界坐标上**。
- [ ] 连续快速双击 `R` 键能正常打断慢速换弹，触发 `fastReloadTime` 极速换弹并扣减原弹匣余弹。
- [ ] 点击 `[导出 JSON 配置]` 能完整复制当前所有滑块调节后的参数 JSON。
```

你可以直接将这份 `.md` 文件发送给你的本地执行模型，并附上指令：**“请严格按照 `fps_tacticade_tuning_spec.md` 的规范，重构当前项目中的武器控制器与调参 UI。”** 如果你希望针对特定引擎（如纯 Three.js、Babylon.js 或纯 2D Canvas 伪 3D）进一步细化接口，随时告诉我！