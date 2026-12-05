# 更新日志 / CHANGELOG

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
