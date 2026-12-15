# WanAnimatePreprocessV2

[简体中文](readme.md) · English

## About

Prepare motion guides for Wan animation with pose refinement, face tracking, and jitter analysis. Combine skeletons with depth and edge maps.

**Features**

- 3D pose refinement and jitter scoring across frames
- Blink and gaze tracking
- Depth, pose, edge and normal maps

<details>
<summary>Supported options for common parameters</summary>

- [Pose and Face Detection (V2)](docs-en/ports-01.md#node-9) · `iris_smoothing_method`  
  `one_euro` · `ema` · `none`
- [Pose and Face Detection (V2)](docs-en/ports-01.md#node-9) · `crop_mode`  
  `default` · `expression_lock` · `jitterless` · `auto` · `action`
- [Pose and Face Detection (V2)](docs-en/ports-01.md#node-9) · `smoothing_method`  
  `one_euro` · `ema` · `gaussian` · `none`
- [Pose and Face Detection (V2)](docs-en/ports-01.md#node-9) · `auto_smoothing_method`  
  `legacy_ema` · `one_euro` · `ema` · `gaussian` · `none`
- [Pose and Face Detection (V2)](docs-en/ports-01.md#node-9) · `eye_open_mode`  
  `blinks_only` · `all_frames`

</details>

<a name="catalog"></a>

[Browse all 16 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Find pose jitter across video frames</summary>

1. Read the driving video frames.
2. Detect the subject’s pose.
3. Draw a skeleton for each frame.
4. Check for jitter across frames.

Nodes · [Pose and Face Detection (V2)](docs-en/ports-01.md#node-9) · [Draw ViT Pose (V2)](docs-en/ports-01.md#node-7) · [Wan Quality Scorer — Temporal Jitter (V2)](docs-en/ports-02.md#node-16)

![Find pose jitter across video frames (Chinese diagram)](docs-cn/art/workflow.svg)

![Pose and Face Detection (V2) wiring diagram](docs-cn/art/node-009.svg)

</details>

<details>
<summary>Isolate the Canny edge map</summary>

Use the `canny_only` layout with thresholds of `100` and `200` and an aperture of `3`.

Example node · [Depth + Pose + Canny Combined (V2)](docs-en/ports-01.md#node-6)

![Isolate the Canny edge map](docs-cn/art/node-006.svg)

</details>

## ComfyUI workflow

[Isolate the Canny edge map · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/110-canny-map.json)

The preview should measure `96 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-wananimatepreprocessv2-offline@1.10.9 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Pose and Face Detection (V2)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](readme.md#original)
