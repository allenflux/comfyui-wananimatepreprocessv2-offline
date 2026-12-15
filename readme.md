# WanAnimatePreprocessV2

简体中文 · [English](README.en.md)

## 简介

在姿态和人脸检测基础上加入三维姿态细化、视线与眨眼分析，以及深度、骨架和边缘条件组合。

**主要功能**

- 细化三维姿态并评估帧间抖动
- 提取眨眼和视线方向信息
- 输出深度图、姿态图、边缘图和法线图

<details>
<summary>常用参数的可选值</summary>

- [Pose and Face Detection (V2)](docs-cn/ports-01.md#node-9) · `iris_smoothing_method`  
  `one_euro` · `ema` · `none`
- [Pose and Face Detection (V2)](docs-cn/ports-01.md#node-9) · `crop_mode`  
  `default` · `expression_lock` · `jitterless` · `auto` · `action`
- [Pose and Face Detection (V2)](docs-cn/ports-01.md#node-9) · `smoothing_method`  
  `one_euro` · `ema` · `gaussian` · `none`
- [Pose and Face Detection (V2)](docs-cn/ports-01.md#node-9) · `auto_smoothing_method`  
  `legacy_ema` · `one_euro` · `ema` · `gaussian` · `none`
- [Pose and Face Detection (V2)](docs-cn/ports-01.md#node-9) · `eye_open_mode`  
  `blinks_only` · `all_frames`

</details>

<a name="catalog"></a>

[查看全部 16 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>定位视频中的姿态抖动</summary>

检测驱动视频中的姿态和面部特征，按需细化三维姿态，组合深度图、骨架图与边缘图。检查动作较快的片段，定位关键点抖动或跟踪丢失的帧。

相关节点　[Pose and Face Detection (V2)](docs-cn/ports-01.md#node-9) · [Draw ViT Pose (V2)](docs-cn/ports-01.md#node-7) · [Wan Quality Scorer — Temporal Jitter (V2)](docs-cn/ports-02.md#node-16)

![定位视频中的姿态抖动](docs-cn/art/workflow.svg)

![Pose and Face Detection (V2) 接线图](docs-cn/art/node-009.svg)

</details>

<details>
<summary>单独提取边缘图</summary>

启用 `canny_only` 布局，使用 `100` 和 `200` 分别作为低阈值和高阈值，并将卷积核尺寸设为 `3`。

示例节点　[Depth + Pose + Canny Combined (V2)](docs-cn/ports-01.md#node-6)

![单独提取边缘图](docs-cn/art/node-006.svg)

</details>

## ComfyUI 工作流

[单独提取边缘图 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/110-canny-map.json)

预览图尺寸应为 `96 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-wananimatepreprocessv2-offline@1.10.9 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Pose and Face Detection (V2)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
