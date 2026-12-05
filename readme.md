# Crosshair Bobbing Remake — 26.3 Fabric 移植

把 1.21.1 的 **Crosshair Bobbing**（准星跟随视角摇晃）移植到 **Minecraft 26.3 / Fabric**，
并保证与 **DynamicCrosshair 9.15+26.3-fabric** 同时安装时两者互不干扰。

* 上游工程：`CrosshairBobbingMod-Remake-1.21.1-fabric-1.21.1`（包名 `krash220.xbob`，GPL-3.0）
* 移植基线：`xbob-26.1.2`（已经过完整运行时验证的 26.1.2 版本）
* 目标版本：Minecraft `26.3`，Fabric Loader `0.20.1`，Fabric API `0.167.0+26.3`，Java `25`
* 产物：`build/libs/xbob-2.0.0+26.3.jar`（client-only）

## 1. 构建

```bash
# 需要 JDK 25 与 Gradle 9.8+（Loom 1.19.6 要求 Gradle >= 9.8）
export JAVA_HOME=/path/to/jdk-25
gradle build            # 或 ./gradlew build
```

`gradle.properties`：

```properties
minecraft_version=26.3
loader_version=0.20.1
fabric_version=0.167.0+26.3
modmenu_version=21.0.1
fabric.loom.disableObfuscation=true
org.gradle.vfs.watch=false
```

26.x 的 Minecraft 不再提供 mappings，Loom 必须关闭混淆处理；此时 Loom 合并出来的 jar 是空壳
（`minecraft-merged.jar` 只有 22 字节），所以 `build.gradle` 里要把 Loom 缓存中命名后的
客户端 jar 直接挂到编译期 classpath：

```groovy
implementation files("${gradle.gradleUserHomeDir}/caches/fabric-loom/${project.minecraft_version}/minecraft-client.jar")
```

## 2. 相对 26.1.2 的移植改动

| 26.1.2 | 26.3 |
| --- | --- |
| `Gui.extractCrosshair(GuiGraphicsExtractor, DeltaTracker)` | 准星逻辑移到新类 `Hud.extractCrosshair(GuiGraphicsExtractor, DeltaTracker)`（`Gui.hud` 字段），`GuiMixin` → `HudMixin` |
| `GameRenderer.getMainCamera()` | `GameRenderer.mainCamera()` |
| `GameRenderer.getGameRenderState()` | `GameRenderer.gameRenderState()`（`GameRenderState.levelRenderState / optionsRenderState / windowRenderState`） |
| `ItemInHandRenderer.mainHandHeight / oMainHandHeight / mainHandItem` | 类改名为 `FirstPersonHandsAndItemsRenderer`；状态移到 `PlayerRenderState.firstPersonHandsAndItems`（`FirstPersonHandsAndItemsRenderState.mainHandHeight / oldMainHandHeight / mainHandItem`） |
| `LocalPlayer.portalEffectIntensity / spinningEffectTime / spinningEffectSpeed` | 统一为 `PlayerRenderState.portalEffectIntensity / nauseaEffectIntensity / spinningEffectAngle` |
| `Options.hideGui` | `mc.gui.hud.isHidden()`（`Gui.hud`，F1 隐藏 HUD） |
| `Minecraft.setScreen(Screen)` | `Minecraft.setScreenAndShow(Screen)` |
| `Minecraft.options.hideGui`（gametest 里） | `mc.gui.hud.isHidden() / toggle()` |
| `LivingEntity.getAttackAnim(float)`、`player.swinging` | 挥手动画重写为 `LivingEntity.SwingState` / `SwingAnimation` 组件：`getSwingAnimation(float)`、`isSwinging()` |
| `DebugScreenEntries.THREE_DIMENSIONAL_CROSSHAIR`（`ResourceLocation`） | 改为 `net.minecraft.resources.Identifier` |
| `GameRenderer.bobHurt/bobView(CameraRenderState, PoseStack)` | 签名不变（`GameRendererAccessor` 仍是 `@Invoker`） |
| `CameraRenderState.hudFov / projectionMatrix / depthFar` | 不变；3D HUD 投影仍是 `Projection.setupPerspective(0.05f, depthFar, hudFov, width, height)` |
| `GuiGraphicsExtractor.pose()` / `blitSprite` 快照 `Matrix3x2f` | 不变（准星 sprite 依旧继承压入的 pose） |

准星变换仍然完全在 CPU 上算：用 `org.joml.Matrix4f` 复制 HUD 投影 → `bobHurt` → `bobView` →
反胃/传送门扭曲（26.3 的公式：`skew = 5/(i²+5) - 0.04i`，绕 `(0, √2/2, √2/2)` 旋转 `spinningEffectAngle`）→
CameraOverhaul（可选，反射）→ 手持物品切换位移，然后把屏幕中心点的世界坐标 `(0,0,-dist)` 与
`(0,1,-dist)` 投影回 NDC 得到 `offsetX/offsetY` 与倾斜角 `angle`，最后以
`translate(center) → translate(offset) → rotate(angle) → scale(scale, scale*scaleBow) → translate(-center)`
的顺序应用到 `pose()` 上。

### 2.1 弩蓄力动画修复（xbow 开关）

原版（1.20.2 上游 / 1.9.2 发布版）的弩蓄力动画由 `MainMod` 里两段共用同一进度值的代码驱动：

```
angle += usingProgress / 0.9 * 360;            // 蓄力期间准星转一圈
scale *= fract(1 - usingProgress / 0.9) ...;    // 同时来回脉动
```

这段代码隐含假设 `usingProgress` 会在 25 tick 的蓄力过程中从 0 走到 1。但弩的 `Item.getUseDuration()` 是 72000（防止 `startUsingItem` 立刻结束的安全上限，26.1.2 与 26.3 实测都是这个值），照搬 `f / item.getUseDuration(player)` 得到的进度只有 0.0004 左右——结果是**蓄力时准星只瞬间放大到约 1.8 倍，既不转也不脉动**，充满后又瞬间弹回，这正是“蓄力动画不对”的原因。

修复（`game/api/Player.java` 的 `usingItemProgress`）：对 `ItemUseAnimation.CROSSBOW` 改用原版自己的蓄力进度

```java
return Math.min(f / CrossbowItem.getChargeDuration(item, player), 1.0f);
```

`CrossbowItem.getChargeDuration` 为 `floor(modifyCrossbowChargingTime(stack, user, 1.25f) * 20)` = 25 tick（快速装填附魔会缩短），因此进度可以 0→1 走完，动画恢复为“转满 360° + 五次脉动 + 充满时正好回正”，与 `xbow` 开关联动；食物 / 弓 / 三叉戟分支不受影响。

26.3 实测（gametest 逐 tick 采样）：

```
tick  0  progress 0.04  angle  12.1°  scale 1.67
tick  6  progress 0.28  angle 110.7°  scale 1.37
tick 12  progress 0.56  angle 223.4°  scale 1.72
tick 18  progress 0.80  angle 317.8°  scale 1.47
tick 21  progress 0.92  angle 131.1°  scale 1.00   （进入回正段）
tick 23  progress 1.00  angle   0.0°  scale 1.00   （充满，等价 360°）
```

## 3. 与 DynamicCrosshair 9.15+26.3 的兼容

DynamicCrosshair 9.15 用 `HudMixin` 的 `@WrapOperation` 替换 `Hud.extractCrosshair` 里那次
`GuiGraphicsExtractor.blitSprite(...)` 调用（`CrosshairRenderer.wrapRender(...)`），因此它画出的准星
同样走本模组压入的 pose：

1. **默认配置**（`fixCenteredCrosshair = false`）：DC 用原版坐标绘制，自动继承晃动位移 + 倾斜，无需额外处理。
2. **开启 “fix centered crosshair”**（`config/dynamiccrosshair.json5` 里 `"fixCenteredCrosshair": true`）：
   DC 会执行 `pose.setTranslation(dx, dy)`——绝对位移会把手晃整个抹掉。本模组用
   `@Pseudo @Mixin(targets = "mod.crend.dynamiccrosshair.render.CrosshairRenderer")` 拦截
   `fixCenteredCrosshairPre(GuiGraphicsExtractor, int, int)`，把绝对 `setTranslation` 换成相对
   `translate`（`DynamicCrosshairCompat.applyRelativeCenter`），于是“居中修正”与“准星晃动”可以同时生效。
3. 未安装 DC 时（`FabricLoader.isModLoaded("dynamiccrosshair") == false`）以上逻辑全部不走，
   回落到原版准星，已实测无异常。

## 4. 运行时自动化验证（Fabric client gametest）

`src/main/java/krash220/xbob/gametest/BobbingClientGameTest.java` 创建单人世界 → 低头看地面
（让屏幕中心点距离足够近，位移可测量）→ 记录站立/行走/关闭 `bob` 三种状态的准星内部偏移与倾角 →
截图 → 打开配置界面截图。26.3 下新增了 Gradle 任务，直接跑：

```bash
# 不装 DynamicCrosshair
gradle xbobGametest

# 装 DynamicCrosshair（jar 放在任意路径，classpath 追加即可）
gradle xbobGametest -PdcJar=../dynamiccrosshair-9.15+26.3-fabric.jar

# 换测试类
gradle xbobGametest -Ptest=OtherClientGameTest
```

任务内部等价于：

```
java -Dfabric.development=true -Dfabric.side=client -Dfabric.gameVersion=26.3 \
     -Dfabric.client.gametest=true -Dfabric.client.gametest.modid=xbob \
     -Dfabric.client.gametest.test=BobbingClientGameTest \
     -cp "<runtimeClasspath>[;<dynamiccrosshair jar>]" \
     net.fabricmc.loader.impl.launch.knot.KnotClient \
     --version 26.3 --gameDir ./run --username Dev \
     --uuid 00000000000000000000000000000000 --accessToken 0
```

实测结果（窗口 854×480，2026-11-28 实机跑通）：

| 场景 | 内部 offset（x / y，GUI 像素） | 倾角 | DC 钩子命中 | 结果 |
| --- | --- | --- | --- | --- |
| 未安装 DC：站立 | 0.0 / 0.0 | 0.0° | – | BUILD SUCCESSFUL |
| 未安装 DC：行走 | 峰值 5.10 / 8.75（截图瞬时 2.00 / -8.17） | 0.167° | – | 准星跟随晃动 |
| 未安装 DC：行走 + bob 关闭 | 0.0 / 0.0 | 0.0° | – | 完全回正 |
| DC 9.15 默认配置 | 峰值 5.09 / 8.75（瞬时 1.77 / -8.31） | 0.167° | 0（不需要） | DC 准星继承 pose |
| DC 9.15 + fix centered | 峰值 5.09 / 8.75（瞬时 1.89 / -8.24） | 0.167° | **187** | 兼容路径生效、画面不漂移 |

截图见 `run/screenshots/`（`xbob-1-idle`、`xbob-2-walking`、`xbob-4-walking-nobob`、`xbob-3-config`，以及弩蓄力过程的 `xbob-6-xbow-charge-6 / -21 / -31`）；gametest 会把弩蓄力逐 tick 的 using/progress/angle/scale 打进日志；
配置界面为 8 个开关（bob / sneak / item / aim / spear / xbow / eat / atk），与 26.1.2 一致。

## 5. 源码结构

```
src/main/java/krash220/xbob/
├── MainMod.java                      准星位移/旋转/缩放的数学逻辑
├── game/api/
│   ├── Config.java                   配置项 + 配置界面（ModMenu 入口）
│   ├── DynamicCrosshairCompat.java   DC 兼容层（present/transforming/相对居中）
│   ├── Loader.java / Logger.java / Player.java / Render.java
│   └── bus/{GuiBus,PlayerBus}.java    渲染与攻击事件总线
├── gametest/BobbingClientGameTest.java
├── mixin/                            HudMixin、GameRendererAccessor、CameraAccessor、
│                                     LivingEntityAccessor、EntityHurtMixin、
│                                     MultiPlayerGameModeMixin、DynamicCrosshairCompatMixin
└── platform/FabricLoader.java        客户端入口（注册事件 + 读配置）
```
