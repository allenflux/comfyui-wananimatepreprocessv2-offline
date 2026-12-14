# WanAnimatePreprocessV2 · 接线图册

[返回节点索引](../readme.md#catalog)　·　[上一页](ports-01.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Wan Iris ControlNet Conditioning (V2)](#node-11) | `WanIrisControlNetV2` | 8 / 3 | `IMAGE` · `MASK` · `STRING` |
| [EAR Blink Detector](#node-12) | `EARBlinkDetectorC2C` | 5 / 0 | `STRING` · `INT` · `FLOAT` |
| [Pupil Dilation Tracker](#node-13) | `PupilDilationTrackerC2C` | 6 / 1 | `STRING` · `FLOAT` |
| [Saccade Classifier (300°/s)](#node-14) | `SaccadeClassifierC2C` | 6 / 0 | `STRING` · `INT` · `FLOAT` |
| [Wan SH Lighting Transfer (V2)](#node-15) | `WanSHLightingTransferV2` | 5 / 4 | `IMAGE` · `STRING` |
| [Wan Quality Scorer — Temporal Jitter (V2)](#node-16) | `WanQualityScorerJitterV2` | 7 / 1 | `STRING` · `FLOAT` · `INT` |

<a name="node-11"></a>

### Wan Iris ControlNet Conditioning (V2)

工作流标识 `WanIrisControlNetV2`　·　菜单 `WanAnimatePreprocess_V2/Gaze`

![Wan Iris ControlNet Conditioning (V2) · 接线图](art/node-011.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `iris_data_json` | `STRING` | 文本 |
| 必填 | `image_width` | `INT` | 64 ～ 8192 |
| 必填 | `image_height` | `INT` | 64 ～ 8192 |
| 必填 | `render_style` | `COMBO` | 下拉选项 |
| 必填 | `iris_radius_px` | `INT` | 1 ～ 80 |
| 必填 | `arrow_scale_px` | `FLOAT` | 0.0 ～ 400.0 |
| 必填 | `heatmap_sigma_px` | `FLOAT` | 1.0 ～ 400.0 |
| 必填 | `background` | `COMBO` | 下拉选项 |
| 可选 | `face_bboxes` | `BBOX` | — |
| 可选 | `reference_image` | `IMAGE` | 图像批次 |
| 可选 | `overlay_alpha` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `control_image` | `IMAGE` | 图像批次 |
| 输出 2 | `iris_mask` | `MASK` | 遮罩 |
| 输出 3 | `info` | `STRING` | 文本 |

<a name="node-12"></a>

### EAR Blink Detector

工作流标识 `EARBlinkDetectorC2C`　·　菜单 `WanAnimatePreprocess_V2/KANIBUS`

![EAR Blink Detector · 接线图](art/node-012.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pose_data` | `POSEDATA` | — |
| 必填 | `threshold` | `FLOAT` | 0.05 ～ 0.5 |
| 必填 | `min_consecutive_frames` | `INT` | 1 ～ 30 |
| 必填 | `fps` | `FLOAT` | 1.0 ～ 240.0 |
| 必填 | `smooth_window` | `INT` | 1 ～ 9 |
| 输出 1 | `blink_report_json` | `STRING` | 文本 |
| 输出 2 | `ear_series_json` | `STRING` | 文本 |
| 输出 3 | `blink_count` | `INT` | 整数 |
| 输出 4 | `blink_rate_hz` | `FLOAT` | 浮点数 |

<a name="node-13"></a>

### Pupil Dilation Tracker

工作流标识 `PupilDilationTrackerC2C`　·　菜单 `WanAnimatePreprocess_V2/KANIBUS`

![Pupil Dilation Tracker · 接线图](art/node-013.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pose_data` | `POSEDATA` | — |
| 必填 | `normaliser` | `COMBO` | 下拉选项 |
| 必填 | `event_threshold` | `FLOAT` | 1.0 ～ 3.0 |
| 必填 | `min_consecutive_frames` | `INT` | 1 ～ 60 |
| 必填 | `smooth_window` | `INT` | 1 ～ 31 |
| 必填 | `fps` | `FLOAT` | 1.0 ～ 240.0 |
| 可选 | `face_bboxes` | `BBOX` | — |
| 输出 1 | `dilation_report_json` | `STRING` | 文本 |
| 输出 2 | `radius_series_json` | `STRING` | 文本 |
| 输出 3 | `mean_normalized` | `FLOAT` | 浮点数 |
| 输出 4 | `stddev_normalized` | `FLOAT` | 浮点数 |

<a name="node-14"></a>

### Saccade Classifier (300°/s)

工作流标识 `SaccadeClassifierC2C`　·　菜单 `WanAnimatePreprocess_V2/KANIBUS`

![Saccade Classifier (300°/s) · 接线图](art/node-014.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pose_data` | `POSEDATA` | — |
| 必填 | `fps` | `FLOAT` | 1.0 ～ 240.0 |
| 必填 | `velocity_threshold_deg_s` | `FLOAT` | 30.0 ～ 1000.0 |
| 必填 | `min_consecutive_frames` | `INT` | 1 ～ 30 |
| 必填 | `one_euro_min_cutoff` | `FLOAT` | 0.1 ～ 10.0 |
| 必填 | `one_euro_beta` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `saccade_report_json` | `STRING` | 文本 |
| 输出 2 | `velocity_series_json` | `STRING` | 文本 |
| 输出 3 | `saccade_count` | `INT` | 整数 |
| 输出 4 | `saccade_rate_hz` | `FLOAT` | 浮点数 |

<a name="node-15"></a>

### Wan SH Lighting Transfer (V2)

工作流标识 `WanSHLightingTransferV2`　·　菜单 `WanAnimatePreprocess_V2/Lighting`

![Wan SH Lighting Transfer (V2) · 接线图](art/node-015.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `source_image` | `IMAGE` | 图像批次 |
| 必填 | `source_normal` | `IMAGE` | 图像批次 |
| 必填 | `operation` | `COMBO` | `fit_only` / `transfer` / `rotate_lights` |
| 必填 | `rotate_yaw_deg` | `FLOAT` | -180.0 ～ 180.0 |
| 必填 | `intensity` | `FLOAT` | 0.0 ～ 4.0 |
| 可选 | `source_albedo` | `IMAGE` | 图像批次 |
| 可选 | `target_image` | `IMAGE` | 图像批次 |
| 可选 | `target_normal` | `IMAGE` | 图像批次 |
| 可选 | `target_albedo` | `IMAGE` | 图像批次 |
| 输出 1 | `relit_image` | `IMAGE` | 图像批次 |
| 输出 2 | `sh_coeffs_json` | `STRING` | 文本 |
| 输出 3 | `shading_map` | `IMAGE` | 图像批次 |

<a name="node-16"></a>

### Wan Quality Scorer — Temporal Jitter (V2)

工作流标识 `WanQualityScorerJitterV2`　·　菜单 `WanAnimatePreprocess_V2/Quality`

![Wan Quality Scorer — Temporal Jitter (V2) · 接线图](art/node-016.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pose_data_json` | `STRING` | 文本 |
| 必填 | `image_diagonal_px` | `FLOAT` | 64.0 ～ 16384.0 |
| 必填 | `confidence_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `max_velocity_px` | `FLOAT` | 1.0 ～ 1000.0 |
| 必填 | `expression_window` | `INT` | 2 ～ 60 |
| 必填 | `bad_velocity_thr_px` | `FLOAT` | 1.0 ～ 1000.0 |
| 必填 | `bad_visibility_thr` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `expression_coeffs_json` | `STRING` | 文本 |
| 输出 1 | `metrics_json` | `STRING` | 文本 |
| 输出 2 | `quality_score` | `FLOAT` | 浮点数 |
| 输出 3 | `mean_body_velocity` | `FLOAT` | 浮点数 |
| 输出 4 | `mean_face_velocity` | `FLOAT` | 浮点数 |
| 输出 5 | `mean_expression_jitter` | `FLOAT` | 浮点数 |
| 输出 6 | `bad_frame_count` | `INT` | 整数 |

[返回节点索引](../readme.md#catalog)　·　[上一页](ports-01.md)
