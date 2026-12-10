# HybridLumenGI 开发交接

**2026-12-10 暂停开发。** 当前公开交付为实验性 Release262。原计划的 G0 已锁定，原第 6 节的 G1／G2 已完成本机代表性验收。G3–G5 与第 8／9 节专项仍有待验收项目。[原始四项目标与十项工作流](OriginalDevelopmentPlan.md) · [生产关卡](ProductionPlan.md#6-按依赖交付的关卡)

## 公开版本和本地成果

| 状态 | 源码与可用成果 |
| --- | --- |
| 公开 Release262 | `release262-demo` 指向产品提交 `7a17440fc0574b25b03e8613279a31071642467f`。Windows 演示从同版可编辑工程包的独立解压目录构建。公开主线在产品提交之后补有交付记录和本文。 [发布页](https://github.com/Ranko-sama/HybridLumenGI/releases/tag/release262-demo) · [同源交付记录](../LocalComparison/Review/automatic-hlod-page-admission-333/delivery.json) |
| Release263 候选 | 源码备份分支 `codex/release263-local` 指向 `75bfb271d7fe80f57a07ee8edeba4201ba08705e`。固定 3 cm 双层的 DX12 对照中，后层滤波值与最终合成的绿色值均由 `0.000967503` 归零，置信度保持为 `1`，同平面控制逐值一致。普通 Win64 构建已成功，报告记录 `0` 错误、`6` 警告。[GitHub 备份分支](https://github.com/Ranko-sama/HybridLumenGI/tree/codex/release263-local) |

Release263 的工程 ZIP、Player 与构建记录保存在原开发机。候选对照和原始读回位于备份分支的 `LocalComparison/Review/spatial-layer-filter-334/`。

| 本地成果 | 路径 |
| --- | --- |
| 可编辑工程 ZIP | `I:/Unity test/Comparison/Packages/HybridLumenGI-Release263-UnityProject.zip` |
| 普通 Win64 Player 与构建报告 | `I:/Unity test/Comparison/Builds/LocalRelease263/`，其中有 `HybridLumenGIPlayer.exe` 和 `build-result.json` |
| Unity 退出回执与编辑器日志 | `I:/Unity test/Comparison/PortableUnified263Build/native-exit.json`、`I:/Unity test/Logs/PortableUnified263Build.log` |
| 工程打包记录与后续发布脚本 | 仓库本地 `Temp/SpatialLayerFilter334/delivery/` |

原开发机另有未跟踪的 Slot 1 材质属性块历史草稿，见 `LocalComparison/Harness/Slot1MpbScreenHistory*`、`LocalComparison/Implementation/ValidationV2/REFERENCE-NEXT.md` 与 `LocalComparison/Review/slot1-mpb-screen-history-01/`。这些文件保留在原工作区，处于草稿状态。

## 打开示例和定位源码

1. 体验时完整解压 Release262 的 Windows 包，运行 `Start-LocalRelease.cmd`。按 `F5` 查看仅间接光，`C` 换墙色，`L` 开关解析灯，`M` 启停门运动。`4` 请求软件追踪，`5` 优先请求 DXR，`F2` 记录实际后端与运行状态。包内 `PictureComparison/index.html` 收录各版原始对照的画册。[下载与操作](../README.md#开始体验)
2. 开发时解压对应的可编辑工程 ZIP，用 Unity Hub 打开含 `Assets`、`Packages`、`ProjectSettings` 的目录。基线为 Unity **6000.0.85f1**、URP **17.0.4**、Windows x64／Mono／DX12／Linear，记录设备为 RTX 2080 Ti。打开 `Assets/HLGINeutral106/Variant/NeutralThreeRooms.unity`。普通构建入口为 `HybridLumenGI.Editor.HybridLumenGIPlayerBuild.Build`，示例默认 960×540、半分辨率 GI、2 条射线、4 级滤波。原开发机使用 `I:/Unity test/Start-Unity.ps1`，其他机器可按公开工程说明构建。[打开与重建](UnifiedUnityProject.md) · [批处理构建](BatchPlayerBuild.md)
3. 安装到其他 Unity 工程时，按说明保留 `.meta` 引用，并在实际使用的 Universal Renderer Data 上装配一次 Renderer Feature。保存场景编辑后，如分页源网格、贴图或材质改动，使用导出工具重新生成对应页。当前范围以 DX12 的 Base Game 相机、显式启用的 Scene View 和普通不透明／裁剪 URP Lit 为主。形变使用可读网格或骨骼快照。[接入和升级回退](Implementation.md) · [支持矩阵](ProductionPlan.md#当前支持范围与证据层级)

| 要修改的路径 | 入口 |
| --- | --- |
| 相机准备、Render Graph、缓存更新与预算 | [Renderer Feature](../Runtime/HybridLumenGIRendererFeature.cs) · [Surface Cache](../Runtime/HybridLumenGISurfaceCache.cs) |
| 屏幕取样、时域历史、空间滤波和最终合成 | [计算内核](../Runtime/Resources/HybridLumenGI/HybridLumenGIKernels.hlsl) · [合成着色器](../Runtime/Resources/HybridLumenGI/HybridLumenGIComposite.shader) · [几何与历史合同](GeometryHistoryContracts.md) |
| 精确软件与 DXR 几何 | [软件三角 BVH](../Runtime/HybridLumenGISoftwareTriangleBvh.cs) · [DXR 后端](../Runtime/HybridLumenGIHardwareBackend.cs) |
| 独立资产页、HLOD 发布和 GPU 退休 | [导出器](../Editor/HybridLumenGIAssetPageBuilder.cs) · [运行时分页](../Runtime/HybridLumenGIAssetPageStreamer.cs) · [场景发布](../Runtime/HybridLumenGIScene.cs) · [退休协调](../Runtime/HybridLumenGIResourceRetirement.cs) |

修改重建时，应保留可信黑与未知样点的区别。原生替换在缺少可信支持时保留已有照明。修改流式加载时，应保留完整组和实际照明就绪门，旧资源经最终读者的 GPU 完成门退休。Release262 的相同额度双组实测中，一组成功发布完整细节，另一组保留粗根；两路逻辑页驻留峰值均为 `19,144 B`。[原生合成](NativeDiffuseComposition.md) · [HLOD 发布合同](HlodStreaming.md) · [双组对照](../LocalComparison/Review/automatic-hlod-page-admission-333/result.md)

## 剩余验收与可复用证据

| 原计划 | 暂停时的判断 |
| --- | --- |
| G0 本机基线 | 已锁定 960×540／30 FPS。GI 三个时间区间按同一源帧求和，p95 ≤ 25 ms；进程 local 有限采样峰值 ≤ 1 GiB，nonlocal 与应用 Present 单列。 [预算口径](GpuBudget.md#当前已确认的起始验收目标) |
| G1／G2 传输与世界几何 | 第 6 节本机代表性验收通过。第 8／9 节的图集／锚点、材质与 UV 接缝、卡池复用以及软件／DXR 材质专项按各自范围保留。静态双槽接缝已有图集和锚点结果，三角绑定读数仍不足以关闭该项。 [验收表](ProductionPlan.md#6-按依赖交付的关卡) · [接缝记录](../LocalComparison/Review/material-uv-seam-01/result.md) |
| G3 动态稳定性 | 固定两室关门恢复、遮挡显露边缘等已按各自范围修复。完整路线的配对画质、连续弱拖尾和跨光路收敛仍待验收。统一示例的画质取舍是优先减少运动颗粒，允许适度变柔，旧门轮廓不得明显加重。 [动态画面对照](../LocalComparison/Review/dynamic-picture-comparison-01/report.md) · [边缘合成修复](../LocalComparison/Review/composite-layer-edge-332/result.md) |
| G4 流式规模与后端 | 已有固定 30 分钟离场／返近的稳定端点和双组自动准入实测。冷高速首显仍有观察到的覆盖空档，需求退出后的组间接替、完整负载下的资源退休与规模边界仍开放。 [30 分钟实测](../LocalComparison/Review/streaming-sustained-30m-01/result.md) · [冷高速首显](../LocalComparison/Review/cold-crossing-143/result.md) |
| G5 生产放行 | 仍需承诺平台与负载的性能、峰值内存和发布验收，CI 接线按原决定暂缓。Release259 固定精确软件近景 GI p95／p99 为 `39.621／40.006 ms`，local 采样峰值 `547.449 MiB`。Release248 并发 DXR 窗口的 GI p95 与 local 达标，跨活动起点的一次 `37.428 ms` 应用 Present 间隔使全窗判定保持开放。两项各自沿用原版本和负载。 [软件近景](../LocalComparison/Review/software-paired-bounds-329/result.md) · [并发窗口](../LocalComparison/Review/combined-update-present-310/result.md) |

### 四项画质问题的现有答案

| 问题 | 已有实测及其边界 |
| --- | --- |
| 颜色误差 | Release122 同源静止第 119 帧，640×360 归档场景中 Floor／White 的间接光平均亮度较有限参考低 `3.075%／0.831%`。限这两个区域和该参考，地板有两个未知点。 [独立参考](../LocalComparison/Review/archived-runtime-color119-01/result.md) |
| 换色／关灯残留 | 实际棕墙／白地板的 27 个固定点，在发光绿转蓝后约 2 秒剩 `0.0230%` 旧绿，全源关断后约 2 秒剩 `0.0253%`。两项均指该光路的平均旧绿色分量。 [换色](../LocalComparison/Review/final-state-response-01/result.md) · [关断](../LocalComparison/Review/all-source-off-response-01/result.md) |
| 运动拖影 | 同曝光门运动四个时点的云斑减少，旧门轮廓未见明显加重。连续弱拖尾的幅度和时长仍未知。 [同曝光对照](../LocalComparison/Review/four-pass-local-quality-01/result.md) |
| 收敛时间 | 固定发光换色的 Final 区域均值于 `0.194–0.708 s` 首次持续满足与同版蓝色控制的容差。Release250 两骨门停止后，固定地板区域在 `1.334 s` 进入同姿态尾段容差。各数值对应各自场景、量测和控制。 [换色恢复](../LocalComparison/Review/final-state-response-01/result.md) · [两骨门恢复](../LocalComparison/Review/ordinary-skin-motion-313/result.md) |

## 后续恢复开发时

需要继续交付 Release263 时，可从本地分支、已构建 Player 和同源工程包恢复，先按发布记录确认对应源码与安装内容。继续功能开发时，以 [剩余任务](RemainingWork.md) 和 [已关闭缺口](DevelopmentProgress.md) 为依据，优先处理可复现且影响正常画面的颜色或动态问题，再处理能够改变生产判断的流式和预算缺口。复用原路线和曝光，按明确采用条件做必要对照。完整的意见取舍与画质口径见 [画质验收](QualityAcceptance.md)。

原创内容采用 Apache-2.0。再分发时随包保留许可证、第三方许可和原生插件通知。[许可证](../LICENSE) · [NOTICE](../NOTICE) · [原生插件通知](NativeGpuTimingThirdPartyNotices.md)
