# WanAnimatePreprocessV2 · 节点索引

[返回项目首页](../readme.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<details>
<summary>跳转到菜单分组</summary>

- [WanAnimatePreprocess/Pose](#group-1) (1)
- [WanAnimatePreprocessV2/extras](#group-2) (4)
- [WanAnimatePreprocess_V2](#group-3) (5)
- [WanAnimatePreprocess_V2/Gaze](#group-4) (1)
- [WanAnimatePreprocess_V2/KANIBUS](#group-5) (3)
- [WanAnimatePreprocess_V2/Lighting](#group-6) (1)
- [WanAnimatePreprocess_V2/Quality](#group-7) (1)

</details>

<a name="group-1"></a>

### WanAnimatePreprocess/Pose

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Wan Pose 3D Refine — NLF (V2)](ports-01.md#node-1) | `WanPose3DRefineNLFV2` | 9 / 0 | `POSEDATA` · `STRING` |

<a name="group-2"></a>

### WanAnimatePreprocessV2/extras

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Wan Face Controller 3D](ports-01.md#node-2) | `WanFaceController3DV2` | 0 / 13 | `POSEDATA` · `STRING` · `IMAGE` … |
| [Wan Gaze — ETH-XGaze Post-Processor (V2)](ports-01.md#node-3) | `WanGazeETHXGazeV2` | 3 / 4 | `POSEDATA` · `STRING` |
| [Wan Pose Detect — YOLO + ViTPose (V2)](ports-01.md#node-4) | `WanPoseDetectViTPoseV2` | 2 / 8 | `POSEDATA` · `STRING` |
| [Wan Pose Format Convert — OP18 → BODY-25 / COCO-17 / MP-33 (V2)](ports-01.md#node-5) | `WanPoseFormatConvertV2` | 2 / 3 | `POSEDATA` · `POSE_KEYPOINT` · `STRING` |

<a name="group-3"></a>

### WanAnimatePreprocess_V2

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Depth + Pose + Canny Combined (V2)](ports-01.md#node-6) | `DepthPoseCannyCombinedV2` | 22 / 11 | `IMAGE` |
| [Draw ViT Pose (V2)](ports-01.md#node-7) | `DrawViTPoseV2` | 8 / 13 | `IMAGE` · `FLOAT` · `STRING` |
| [ONNX Detection Model Loader (V2)](ports-01.md#node-8) | `OnnxDetectionModelLoaderV2` | 3 / 0 | `POSEMODEL` |
| [Pose and Face Detection (V2)](ports-01.md#node-9) | `PoseAndFaceDetectionV2` | 65 / 10 | `POSEDATA` · `IMAGE` · `STRING` … |
| [Wan-Animate Face Quality Check (V2)](ports-01.md#node-10) | `WanAnimateFaceQualityCheckV2` | 5 / 0 | `IMAGE` · `FLOAT` · `STRING` |

<a name="group-4"></a>

### WanAnimatePreprocess_V2/Gaze

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Wan Iris ControlNet Conditioning (V2)](ports-02.md#node-11) | `WanIrisControlNetV2` | 8 / 3 | `IMAGE` · `MASK` · `STRING` |

<a name="group-5"></a>

### WanAnimatePreprocess_V2/KANIBUS

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [EAR Blink Detector](ports-02.md#node-12) | `EARBlinkDetectorC2C` | 5 / 0 | `STRING` · `INT` · `FLOAT` |
| [Pupil Dilation Tracker](ports-02.md#node-13) | `PupilDilationTrackerC2C` | 6 / 1 | `STRING` · `FLOAT` |
| [Saccade Classifier (300°/s)](ports-02.md#node-14) | `SaccadeClassifierC2C` | 6 / 0 | `STRING` · `INT` · `FLOAT` |

<a name="group-6"></a>

### WanAnimatePreprocess_V2/Lighting

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Wan SH Lighting Transfer (V2)](ports-02.md#node-15) | `WanSHLightingTransferV2` | 5 / 4 | `IMAGE` · `STRING` |

<a name="group-7"></a>

### WanAnimatePreprocess_V2/Quality

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Wan Quality Scorer — Temporal Jitter (V2)](ports-02.md#node-16) | `WanQualityScorerJitterV2` | 7 / 1 | `STRING` · `FLOAT` · `INT` |
