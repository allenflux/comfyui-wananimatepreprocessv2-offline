# WanAnimatePreprocessV2 · Node reference

[Node index](nodes.md) · [Previous](ports-01.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Wan Iris ControlNet Conditioning (V2)](#node-11) | `WanIrisControlNetV2` | 8 / 3 | `IMAGE` · `MASK` · `STRING` |
| [EAR Blink Detector](#node-12) | `EARBlinkDetectorC2C` | 5 / 0 | `STRING` · `INT` · `FLOAT` |
| [Pupil Dilation Tracker](#node-13) | `PupilDilationTrackerC2C` | 6 / 1 | `STRING` · `FLOAT` |
| [Saccade Classifier (300°/s)](#node-14) | `SaccadeClassifierC2C` | 6 / 0 | `STRING` · `INT` · `FLOAT` |
| [Wan SH Lighting Transfer (V2)](#node-15) | `WanSHLightingTransferV2` | 5 / 4 | `IMAGE` · `STRING` |
| [Wan Quality Scorer — Temporal Jitter (V2)](#node-16) | `WanQualityScorerJitterV2` | 7 / 1 | `STRING` · `FLOAT` · `INT` |

<a name="node-11"></a>

### Wan Iris ControlNet Conditioning (V2)

Workflow ID `WanIrisControlNetV2` · Menu `WanAnimatePreprocess_V2/Gaze`

![Wan Iris ControlNet Conditioning (V2) · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `iris_data_json` | `STRING` | Text |
| Required | `image_width` | `INT` | 64 to 8192 |
| Required | `image_height` | `INT` | 64 to 8192 |
| Required | `render_style` | `COMBO` | Dropdown |
| Required | `iris_radius_px` | `INT` | 1 to 80 |
| Required | `arrow_scale_px` | `FLOAT` | 0.0 to 400.0 |
| Required | `heatmap_sigma_px` | `FLOAT` | 1.0 to 400.0 |
| Required | `background` | `COMBO` | Dropdown |
| Optional | `face_bboxes` | `BBOX` | — |
| Optional | `reference_image` | `IMAGE` | Image batch |
| Optional | `overlay_alpha` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `control_image` | `IMAGE` | Image batch |
| Output 2 | `iris_mask` | `MASK` | Mask |
| Output 3 | `info` | `STRING` | Text |

<a name="node-12"></a>

### EAR Blink Detector

Workflow ID `EARBlinkDetectorC2C` · Menu `WanAnimatePreprocess_V2/KANIBUS`

![EAR Blink Detector · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pose_data` | `POSEDATA` | — |
| Required | `threshold` | `FLOAT` | 0.05 to 0.5 |
| Required | `min_consecutive_frames` | `INT` | 1 to 30 |
| Required | `fps` | `FLOAT` | 1.0 to 240.0 |
| Required | `smooth_window` | `INT` | 1 to 9 |
| Output 1 | `blink_report_json` | `STRING` | Text |
| Output 2 | `ear_series_json` | `STRING` | Text |
| Output 3 | `blink_count` | `INT` | Integer |
| Output 4 | `blink_rate_hz` | `FLOAT` | Float |

<a name="node-13"></a>

### Pupil Dilation Tracker

Workflow ID `PupilDilationTrackerC2C` · Menu `WanAnimatePreprocess_V2/KANIBUS`

![Pupil Dilation Tracker · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pose_data` | `POSEDATA` | — |
| Required | `normaliser` | `COMBO` | Dropdown |
| Required | `event_threshold` | `FLOAT` | 1.0 to 3.0 |
| Required | `min_consecutive_frames` | `INT` | 1 to 60 |
| Required | `smooth_window` | `INT` | 1 to 31 |
| Required | `fps` | `FLOAT` | 1.0 to 240.0 |
| Optional | `face_bboxes` | `BBOX` | — |
| Output 1 | `dilation_report_json` | `STRING` | Text |
| Output 2 | `radius_series_json` | `STRING` | Text |
| Output 3 | `mean_normalized` | `FLOAT` | Float |
| Output 4 | `stddev_normalized` | `FLOAT` | Float |

<a name="node-14"></a>

### Saccade Classifier (300°/s)

Workflow ID `SaccadeClassifierC2C` · Menu `WanAnimatePreprocess_V2/KANIBUS`

![Saccade Classifier (300°/s) · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pose_data` | `POSEDATA` | — |
| Required | `fps` | `FLOAT` | 1.0 to 240.0 |
| Required | `velocity_threshold_deg_s` | `FLOAT` | 30.0 to 1000.0 |
| Required | `min_consecutive_frames` | `INT` | 1 to 30 |
| Required | `one_euro_min_cutoff` | `FLOAT` | 0.1 to 10.0 |
| Required | `one_euro_beta` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `saccade_report_json` | `STRING` | Text |
| Output 2 | `velocity_series_json` | `STRING` | Text |
| Output 3 | `saccade_count` | `INT` | Integer |
| Output 4 | `saccade_rate_hz` | `FLOAT` | Float |

<a name="node-15"></a>

### Wan SH Lighting Transfer (V2)

Workflow ID `WanSHLightingTransferV2` · Menu `WanAnimatePreprocess_V2/Lighting`

![Wan SH Lighting Transfer (V2) · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `source_image` | `IMAGE` | Image batch |
| Required | `source_normal` | `IMAGE` | Image batch |
| Required | `operation` | `COMBO` | `fit_only` / `transfer` / `rotate_lights` |
| Required | `rotate_yaw_deg` | `FLOAT` | -180.0 to 180.0 |
| Required | `intensity` | `FLOAT` | 0.0 to 4.0 |
| Optional | `source_albedo` | `IMAGE` | Image batch |
| Optional | `target_image` | `IMAGE` | Image batch |
| Optional | `target_normal` | `IMAGE` | Image batch |
| Optional | `target_albedo` | `IMAGE` | Image batch |
| Output 1 | `relit_image` | `IMAGE` | Image batch |
| Output 2 | `sh_coeffs_json` | `STRING` | Text |
| Output 3 | `shading_map` | `IMAGE` | Image batch |

<a name="node-16"></a>

### Wan Quality Scorer — Temporal Jitter (V2)

Workflow ID `WanQualityScorerJitterV2` · Menu `WanAnimatePreprocess_V2/Quality`

![Wan Quality Scorer — Temporal Jitter (V2) · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pose_data_json` | `STRING` | Text |
| Required | `image_diagonal_px` | `FLOAT` | 64.0 to 16384.0 |
| Required | `confidence_threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `max_velocity_px` | `FLOAT` | 1.0 to 1000.0 |
| Required | `expression_window` | `INT` | 2 to 60 |
| Required | `bad_velocity_thr_px` | `FLOAT` | 1.0 to 1000.0 |
| Required | `bad_visibility_thr` | `FLOAT` | 0.0 to 1.0 |
| Optional | `expression_coeffs_json` | `STRING` | Text |
| Output 1 | `metrics_json` | `STRING` | Text |
| Output 2 | `quality_score` | `FLOAT` | Float |
| Output 3 | `mean_body_velocity` | `FLOAT` | Float |
| Output 4 | `mean_face_velocity` | `FLOAT` | Float |
| Output 5 | `mean_expression_jitter` | `FLOAT` | Float |
| Output 6 | `bad_frame_count` | `INT` | Integer |

[Node index](nodes.md) · [Previous](ports-01.md)
