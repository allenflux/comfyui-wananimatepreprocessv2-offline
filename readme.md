<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="WanAnimatePreprocessV2 · 细化三维姿态并检查跨帧抖动"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/110-canny-map.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

在姿态和人脸检测基础上加入三维姿态细化、视线与眨眼分析，以及深度、骨架和边缘条件组合。可在生成前检查人脸质量和跨帧抖动。

## 使用示例

![读取驱动视频帧 → 检测人物姿态 → 绘制逐帧骨架图 → 检查连续帧抖动](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.10.9**　·　**16** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-wananimatepreprocessv2-offline@1.10.9 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Wan Pose 3D Refine — NLF (V2)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Wan Pose 3D Refine — NLF (V2)](docs-cn/ports-01.md#node-1) | `WanPose3DRefineNLFV2` | 9 / 0 | `POSEDATA` · `STRING` |
| [Wan Face Controller 3D](docs-cn/ports-01.md#node-2) | `WanFaceController3DV2` | 0 / 13 | `POSEDATA` · `STRING` · `IMAGE` … |
| [Wan Gaze — ETH-XGaze Post-Processor (V2)](docs-cn/ports-01.md#node-3) | `WanGazeETHXGazeV2` | 3 / 4 | `POSEDATA` · `STRING` |
| [Wan Pose Detect — YOLO + ViTPose (V2)](docs-cn/ports-01.md#node-4) | `WanPoseDetectViTPoseV2` | 2 / 8 | `POSEDATA` · `STRING` |
| [Wan Pose Format Convert — OP18 → BODY-25 / COCO-17 / MP-33 (V2)](docs-cn/ports-01.md#node-5) | `WanPoseFormatConvertV2` | 2 / 3 | `POSEDATA` · `POSE_KEYPOINT` · `STRING` |
| [Depth + Pose + Canny Combined (V2)](docs-cn/ports-01.md#node-6) | `DepthPoseCannyCombinedV2` | 22 / 11 | `IMAGE` |
| [Draw ViT Pose (V2)](docs-cn/ports-01.md#node-7) | `DrawViTPoseV2` | 8 / 13 | `IMAGE` · `FLOAT` · `STRING` |
| [ONNX Detection Model Loader (V2)](docs-cn/ports-01.md#node-8) | `OnnxDetectionModelLoaderV2` | 3 / 0 | `POSEMODEL` |
| [Pose and Face Detection (V2)](docs-cn/ports-01.md#node-9) | `PoseAndFaceDetectionV2` | 65 / 10 | `POSEDATA` · `IMAGE` · `STRING` … |
| [Wan-Animate Face Quality Check (V2)](docs-cn/ports-01.md#node-10) | `WanAnimateFaceQualityCheckV2` | 5 / 0 | `IMAGE` · `FLOAT` · `STRING` |
| [Wan Iris ControlNet Conditioning (V2)](docs-cn/ports-02.md#node-11) | `WanIrisControlNetV2` | 8 / 3 | `IMAGE` · `MASK` · `STRING` |
| [EAR Blink Detector](docs-cn/ports-02.md#node-12) | `EARBlinkDetectorC2C` | 5 / 0 | `STRING` · `INT` · `FLOAT` |
| [Pupil Dilation Tracker](docs-cn/ports-02.md#node-13) | `PupilDilationTrackerC2C` | 6 / 1 | `STRING` · `FLOAT` |
| [Saccade Classifier (300°/s)](docs-cn/ports-02.md#node-14) | `SaccadeClassifierC2C` | 6 / 0 | `STRING` · `INT` · `FLOAT` |
| [Wan SH Lighting Transfer (V2)](docs-cn/ports-02.md#node-15) | `WanSHLightingTransferV2` | 5 / 4 | `IMAGE` · `STRING` |
| [Wan Quality Scorer — Temporal Jitter (V2)](docs-cn/ports-02.md#node-16) | `WanQualityScorerJitterV2` | 7 / 1 | `STRING` · `FLOAT` · `INT` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-wananimatepreprocessv2-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-WanAnimatePreprocessV2](https://github.com/Likhith-24/ComfyUI-WanAnimatePreprocessV2.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`8` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `2` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `2` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
