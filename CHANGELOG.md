# 更新日志 / CHANGELOG

## 2.0.0+26.3

- 移植到 **Minecraft 26.3 / Fabric**（loom 1.19.6、loader 0.20.1、Fabric API 0.167.0+26.3、ModMenu 21.0.1、Java 25）。
- 26.3 渲染管线迁移：
  - 准星绘制从 `Gui.extractCrosshair` 移到 `net.minecraft.client.gui.Hud.extractCrosshair`，由 `HudMixin` 注入 HEAD/TAIL；
    位姿仍是 `GuiGraphicsExtractor.pose()` 的 `Matrix3x2fStack`，blitSprite 提交时快照矩阵，因此推入的变换仍会被准星继承。
  - `ItemInHandRenderer` 被 `FirstPersonHandsAndItemsRenderer` + `PlayerRenderState.firstPersonHandsAndItems` 取代；
    `ItemInHandRendererAccessor` 已删除。
  - `GameRenderer` 的 FOV / bob 改为读 `CameraRenderState.hudFov`、`projectionMatrix` 与 `gameRenderer.gameRenderState()`；
    HUD 透视矩阵改为 `new Matrix4f().perspective(radians(hudFov), w/h, 0.05f, depthFar)`，与 26.3 原版 3D HUD 一致。
  - 反胃 / 传送门屏幕扭曲改读 `PlayerRenderState.portalEffectIntensity / nauseaEffectIntensity / spinningEffectAngle`。
  - `Minecraft.setScreen` → `setScreenAndShow`；`getAttackAnim` → `isSwinging()/getSwingAnimation()`；`Options.hideGui` → `gui.hud.isHidden()`。
- **弩蓄力动画修复**（与 26.1.2-fix 相同）：按 `CrossbowItem.getChargeDuration(item, player)` 归一化进度，25 tick 内完成旋转与缩放回弹。
- **DynamicCrosshair 兼容**：适配 `dynamiccrosshair 9.15+26.3-fabric`。其 `HudMixin` 用 `@WrapOperation` 包裹 `Hud.extractCrosshair` 的 `blitSprite`；
  `fixCenteredCrosshair=false`（默认）时准星直接继承本模组位姿，无需处理；`fixCenteredCrosshair=true` 时其 `fixCenteredCrosshairPre`
  会写入绝对位移，由本模组的 `@Pseudo` mixin 改成相对位移。
- 实机验证（854x480，GUI scale 2）：行走准星峰值偏移 5.09/8.75 px、倾角 0.167°；DC fix-centered 钩子命中 187 次；
  弩蓄力逐 tick 采样 0°→360° 通过；截图与日志见工程 readme。

## 2.0.0+26.1.2-fix

- **修复：弩（Crossbow）蓄力动画。** 旧实现用物品使用时长计算蓄力进度，而弩的 `getUseDuration` 是 72000 tick 的安全上限，
  实际 25 tick 的蓄力过程中进度只有约 0.0004，导致准星只放大、几乎不旋转，充满后瞬间回弹。
  现改为按 `CrossbowItem.getChargeDuration(item, player)` 归一化，25 tick 内准星完成 0° → 360° 旋转并伴随缩放回弹，
  与原版弩的蓄力节奏一致（受 `xbow` 配置开关控制）。
- 版本号改为 `2.0.0+26.1.2-fix`。
- 新增 `xbobGametest` Gradle 任务（KnotClient + fabric-client-gametest），并在 gametest 中加入弩蓄力逐 tick 采样与截图，
  用于回归验证；DynamicCrosshair 兼容性复测通过（fixCenteredCrosshair 钩子命中 187 次）。

## 2.0.0+26.1.2

- 首次移植到 Minecraft 26.1.2 / Fabric（loom 1.19.3、loader 0.20.1、Fabric API 0.155.3+26.1.2、Java 25）。
- 适配 26.1 新版渲染管线：`Gui.extractCrosshair`、`GuiGraphicsExtractor` + `Matrix3x2fStack`、`CameraRenderState` 等。
- 保持与 DynamicCrosshair 的兼容：默认配置直接继承位姿；`fixCenteredCrosshair=true` 时通过 mixin 把绝对位移改为相对位移。
