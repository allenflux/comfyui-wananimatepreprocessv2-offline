# ComfyUI-WanAnimatePreprocessV2 · 接线图册

[返回节点索引](../readme.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Wan Pose 3D Refine — NLF (V2)](#node-1) | `WanPose3DRefineNLFV2` | 9 / 0 | `POSEDATA` · `STRING` |
| [Wan Face Controller 3D](#node-2) | `WanFaceController3DV2` | 0 / 13 | `POSEDATA` · `STRING` · `IMAGE` … |
| [Wan Gaze — ETH-XGaze Post-Processor (V2)](#node-3) | `WanGazeETHXGazeV2` | 3 / 4 | `POSEDATA` · `STRING` |
| [Wan Pose Detect — YOLO + ViTPose (V2)](#node-4) | `WanPoseDetectViTPoseV2` | 2 / 8 | `POSEDATA` · `STRING` |
| [Wan Pose Format Convert — OP18 → BODY-25 / COCO-17 / MP-33 (V2)](#node-5) | `WanPoseFormatConvertV2` | 2 / 3 | `POSEDATA` · `POSE_KEYPOINT` · `STRING` |
| [Depth + Pose + Canny Combined (V2)](#node-6) | `DepthPoseCannyCombinedV2` | 22 / 11 | `IMAGE` |
| [Draw ViT Pose (V2)](#node-7) | `DrawViTPoseV2` | 8 / 13 | `IMAGE` · `FLOAT` · `STRING` |
| [ONNX Detection Model Loader (V2)](#node-8) | `OnnxDetectionModelLoaderV2` | 3 / 0 | `POSEMODEL` |
| [Pose and Face Detection (V2)](#node-9) | `PoseAndFaceDetectionV2` | 65 / 10 | `POSEDATA` · `IMAGE` · `STRING` … |
| [Wan-Animate Face Quality Check (V2)](#node-10) | `WanAnimateFaceQualityCheckV2` | 5 / 0 | `IMAGE` · `FLOAT` · `STRING` |

<a name="node-1"></a>

### Wan Pose 3D Refine — NLF (V2)

工作流标识 `WanPose3DRefineNLFV2`　·　菜单 `WanAnimatePreprocess/Pose`

```mermaid
flowchart LR
    N["Wan Pose 3D Refine   NLF (V2)"]
    A["pose_data · POSEDATA<br/>images · IMAGE<br/>nlf_model · COMBO<br/>device · COMBO<br/>另有 5 项"] -->|必填| N
    N -->|输出| Z["pose_data · POSEDATA<br/>info · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pose_data` | `POSEDATA` | — |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `nlf_model` | `COMBO` | 下拉选项 |
| 必填 | `device` | `COMBO` | `auto` / `cuda` / `cpu` |
| 必填 | `blend_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `temporal_smoothing` | `BOOLEAN` | 布尔值 |
| 必填 | `smoothing_min_cutoff` | `FLOAT` | 0.05 ～ 10.0 |
| 必填 | `smoothing_beta` | `FLOAT` | 0.0 ～ 5.0 |
| 必填 | `occlusion_fill` | `BOOLEAN` | 布尔值 |
| 输出 1 | `pose_data` | `POSEDATA` | — |
| 输出 2 | `info` | `STRING` | 文本 |

<a name="node-2"></a>

### Wan Face Controller 3D

工作流标识 `WanFaceController3DV2`　·　菜单 `WanAnimatePreprocessV2/extras`

```mermaid
flowchart LR
    N["Wan Face Controller 3D"]
    B["pose_data · POSEDATA<br/>images · IMAGE<br/>model · POSEMODEL<br/>detection_threshold · FLOAT<br/>另有 9 项"] -->|可选| N
    N -->|输出| Z["pose_data · POSEDATA<br/>info · STRING<br/>coeff_time_series_json · STRING<br/>preview_image · IMAGE<br/>另有 8 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `pose_data` | `POSEDATA` | — |
| 可选 | `images` | `IMAGE` | 图像批次 |
| 可选 | `model` | `POSEMODEL` | — |
| 可选 | `detection_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `pose_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `use_clahe` | `BOOLEAN` | 布尔值 |
| 可选 | `detect_rescale` | `FLOAT` | 1.0 ～ 2.0 |
| 可选 | `fallback_to_full_frame` | `BOOLEAN` | 布尔值 |
| 可选 | `reference_pose_data` | `POSEDATA` | — |
| 可选 | `fc3d_config_json` | `STRING` | 文本 |
| 可选 | `landmark_overrides_json` | `STRING` | 文本 |
| 可选 | `pose_overrides_json` | `STRING` | 文本 |
| 可选 | `gaze_overrides_json` | `STRING` | 文本 |
| 输出 1 | `pose_data` | `POSEDATA` | — |
| 输出 2 | `info` | `STRING` | 文本 |
| 输出 3 | `coeff_time_series_json` | `STRING` | 文本 |
| 输出 4 | `preview_image` | `IMAGE` | 图像批次 |
| 输出 5 | `overlay_video` | `IMAGE` | 图像批次 |
| 输出 6 | `keyframes_csv` | `STRING` | 文本 |
| 输出 7 | `pose_diff_json` | `STRING` | 文本 |
| 输出 8 | `lp_rotate_pitch` | `FLOAT` | 浮点数 |
| 输出 9 | `lp_rotate_yaw` | `FLOAT` | 浮点数 |
| 输出 10 | `lp_rotate_roll` | `FLOAT` | 浮点数 |
| 输出 11 | `lp_pupil_x` | `FLOAT` | 浮点数 |
| 输出 12 | `lp_pupil_y` | `FLOAT` | 浮点数 |

<a name="node-3"></a>

### Wan Gaze — ETH-XGaze Post-Processor (V2)

工作流标识 `WanGazeETHXGazeV2`　·　菜单 `WanAnimatePreprocessV2/extras`

```mermaid
flowchart LR
    N["Wan Gaze   ETH-XGaze Post-Processor (V2)"]
    A["pose_data · POSEDATA<br/>images · IMAGE<br/>checkpoint · COMBO"] -->|必填| N
    B["checkpoint_path_override · STRING<br/>device · COMBO<br/>blend · FLOAT<br/>batch_size · INT"] -->|可选| N
    N -->|输出| Z["pose_data · POSEDATA<br/>info · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pose_data` | `POSEDATA` | — |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `checkpoint` | `COMBO` | 下拉选项 |
| 可选 | `checkpoint_path_override` | `STRING` | 文本 |
| 可选 | `device` | `COMBO` | `auto` / `cuda` / `cpu` |
| 可选 | `blend` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `batch_size` | `INT` | 1 ～ 64 |
| 输出 1 | `pose_data` | `POSEDATA` | — |
| 输出 2 | `info` | `STRING` | 文本 |

<a name="node-4"></a>

### Wan Pose Detect — YOLO + ViTPose (V2)

工作流标识 `WanPoseDetectViTPoseV2`　·　菜单 `WanAnimatePreprocessV2/extras`

```mermaid
flowchart LR
    N["Wan Pose Detect   YOLO + ViTPose (V2)"]
    A["images · IMAGE<br/>model · POSEMODEL"] -->|必填| N
    B["detection_threshold · FLOAT<br/>pose_threshold · FLOAT<br/>use_clahe · BOOLEAN<br/>use_blur_for_pose · BOOLEAN<br/>另有 4 项"] -->|可选| N
    N -->|输出| Z["pose_data · POSEDATA<br/>info · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `model` | `POSEMODEL` | — |
| 可选 | `detection_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `pose_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `use_clahe` | `BOOLEAN` | 布尔值 |
| 可选 | `use_blur_for_pose` | `BOOLEAN` | 布尔值 |
| 可选 | `blur_radius` | `INT` | 0 ～ 32 |
| 可选 | `blur_sigma` | `FLOAT` | 0.0 ～ 8.0 |
| 可选 | `rescale` | `FLOAT` | 1.0 ～ 2.0 |
| 可选 | `fallback_to_full_frame` | `BOOLEAN` | 布尔值 |
| 输出 1 | `pose_data` | `POSEDATA` | — |
| 输出 2 | `info` | `STRING` | 文本 |

<a name="node-5"></a>

### Wan Pose Format Convert — OP18 → BODY-25 / COCO-17 / MP-33 (V2)

工作流标识 `WanPoseFormatConvertV2`　·　菜单 `WanAnimatePreprocessV2/extras`

```mermaid
flowchart LR
    N["Wan Pose Format Convert   OP18   BODY-25 / COCO-17 / MP-33 (V2)"]
    A["pose_data · POSEDATA<br/>target_format · COMBO"] -->|必填| N
    B["use_metas · COMBO<br/>emit_face · BOOLEAN<br/>emit_hands · BOOLEAN"] -->|可选| N
    N -->|输出| Z["pose_data · POSEDATA<br/>pose_keypoint · POSE_KEYPOINT<br/>info · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pose_data` | `POSEDATA` | — |
| 必填 | `target_format` | `COMBO` | 下拉选项 |
| 可选 | `use_metas` | `COMBO` | 下拉选项 |
| 可选 | `emit_face` | `BOOLEAN` | 布尔值 |
| 可选 | `emit_hands` | `BOOLEAN` | 布尔值 |
| 输出 1 | `pose_data` | `POSEDATA` | — |
| 输出 2 | `pose_keypoint` | `POSE_KEYPOINT` | — |
| 输出 3 | `info` | `STRING` | 文本 |

<a name="node-6"></a>

### Depth + Pose + Canny Combined (V2)

工作流标识 `DepthPoseCannyCombinedV2`　·　菜单 `WanAnimatePreprocess_V2`

```mermaid
flowchart LR
    N["Depth + Pose + Canny Combined (V2)"]
    A["images · IMAGE<br/>width · INT<br/>height · INT<br/>enable_depth · BOOLEAN<br/>另有 18 项"] -->|必填| N
    B["external_depth_map · IMAGE<br/>damodel_v2 · DAMODEL<br/>da3_model · DA3MODEL<br/>depthcrafter_model · DEPTHCRAFTER_MODEL<br/>另有 7 项"] -->|可选| N
    N -->|输出| Z["depth_map · IMAGE<br/>pose_map · IMAGE<br/>canny_map · IMAGE<br/>normal_map · IMAGE<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `enable_depth` | `BOOLEAN` | 布尔值 |
| 必填 | `enable_pose` | `BOOLEAN` | 布尔值 |
| 必填 | `enable_canny` | `BOOLEAN` | 布尔值 |
| 必填 | `canny_threshold1` | `INT` | 0 ～ 500 |
| 必填 | `canny_threshold2` | `INT` | 0 ～ 500 |
| 必填 | `canny_aperture` | `COMBO` | 下拉选项 |
| 必填 | `depth_colorize` | `BOOLEAN` | 布尔值 |
| 必填 | `depth_invert` | `BOOLEAN` | 布尔值 |
| 必填 | `pose_detection_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `pose_draw_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `combined_layout` | `COMBO` | 下拉选项 |
| 必填 | `depth_backend` | `COMBO` | 下拉选项 |
| 必填 | `enable_normal` | `BOOLEAN` | 布尔值 |
| 必填 | `normal_strength` | `FLOAT` | 0.1 ～ 10.0 |
| 必填 | `blend_mode` | `COMBO` | `none` / `weighted_avg` / `screen` / `linear_dodge` / `max` / `multiply` / `overlay` / `channel_split` |
| 必填 | `depth_weight` | `FLOAT` | 0.0 ～ 4.0 |
| 必填 | `pose_weight` | `FLOAT` | 0.0 ～ 4.0 |
| 必填 | `canny_weight` | `FLOAT` | 0.0 ～ 4.0 |
| 必填 | `normal_weight` | `FLOAT` | 0.0 ～ 4.0 |
| 可选 | `external_depth_map` | `IMAGE` | 图像批次 |
| 可选 | `damodel_v2` | `DAMODEL` | — |
| 可选 | `da3_model` | `DA3MODEL` | — |
| 可选 | `depthcrafter_model` | `DEPTHCRAFTER_MODEL` | — |
| 可选 | `depth_pro_model` | `DEPTH_PRO_MODEL` | — |
| 可选 | `posemodel` | `POSEMODEL` | — |
| 可选 | `external_pose_map` | `IMAGE` | 图像批次 |
| 可选 | `depthcrafter_steps` | `INT` | 1 ～ 100 |
| 可选 | `depthcrafter_guidance` | `FLOAT` | 0.1 ～ 10.0 |
| 可选 | `depthcrafter_window` | `INT` | 1 ～ 200 |
| 可选 | `depthcrafter_overlap` | `INT` | 0 ～ 100 |
| 输出 1 | `depth_map` | `IMAGE` | 图像批次 |
| 输出 2 | `pose_map` | `IMAGE` | 图像批次 |
| 输出 3 | `canny_map` | `IMAGE` | 图像批次 |
| 输出 4 | `normal_map` | `IMAGE` | 图像批次 |
| 输出 5 | `combined_map` | `IMAGE` | 图像批次 |
| 输出 6 | `blended_map` | `IMAGE` | 图像批次 |

<a name="node-7"></a>

### Draw ViT Pose (V2)

工作流标识 `DrawViTPoseV2`　·　菜单 `WanAnimatePreprocess_V2`

```mermaid
flowchart LR
    N["Draw ViT Pose (V2)"]
    A["pose_data · POSEDATA<br/>width · INT<br/>height · INT<br/>retarget_padding · INT<br/>另有 4 项"] -->|必填| N
    B["draw_iris · BOOLEAN<br/>draw_gaze · BOOLEAN<br/>iris_radius · INT<br/>gaze_arrow_len · INT<br/>另有 9 项"] -->|可选| N
    N -->|输出| Z["pose_images · IMAGE<br/>face_video · IMAGE<br/>face_cfg_scale · FLOAT<br/>critic_report_json · STRING<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pose_data` | `POSEDATA` | — |
| 必填 | `width` | `INT` | 64 ～ 2048 |
| 必填 | `height` | `INT` | 64 ～ 2048 |
| 必填 | `retarget_padding` | `INT` | 0 ～ 512 |
| 必填 | `body_stick_width` | `INT` | -1 ～ 20 |
| 必填 | `hand_stick_width` | `INT` | -1 ～ 20 |
| 必填 | `draw_head` | `BOOLEAN` | 布尔值 |
| 必填 | `pose_draw_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `draw_iris` | `BOOLEAN` | 布尔值 |
| 可选 | `draw_gaze` | `BOOLEAN` | 布尔值 |
| 可选 | `iris_radius` | `INT` | 1 ～ 20 |
| 可选 | `gaze_arrow_len` | `INT` | 4 ～ 200 |
| 可选 | `iris_min_confidence` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `iris_color` | `COMBO` | 下拉选项 |
| 可选 | `face_images` | `IMAGE` | 图像批次 |
| 可选 | `face_cfg_scale` | `FLOAT` | 接线输入 |
| 可选 | `enforce_512_face` | `BOOLEAN` | 布尔值 |
| 可选 | `reference_expression_coeffs_json` | `STRING` | 文本 |
| 可选 | `segment_length` | `INT` | 1 ～ 100000 |
| 可选 | `top_k_aus` | `INT` | 1 ～ 52 |
| 可选 | `apply_pose_edits_to_face` | `COMBO` | 下拉选项 |
| 输出 1 | `pose_images` | `IMAGE` | 图像批次 |
| 输出 2 | `face_video` | `IMAGE` | 图像批次 |
| 输出 3 | `face_cfg_scale` | `FLOAT` | 浮点数 |
| 输出 4 | `critic_report_json` | `STRING` | 文本 |
| 输出 5 | `worst_aus_csv` | `STRING` | 文本 |
| 输出 6 | `overall_mae` | `FLOAT` | 浮点数 |

<a name="node-8"></a>

### ONNX Detection Model Loader (V2)

工作流标识 `OnnxDetectionModelLoaderV2`　·　菜单 `WanAnimatePreprocess_V2`

```mermaid
flowchart LR
    N["ONNX Detection Model Loader (V2)"]
    A["vitpose_model · COMBO<br/>yolo_model · COMBO<br/>onnx_device · COMBO"] -->|必填| N
    N -->|输出| Z["model · POSEMODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vitpose_model` | `COMBO` | 下拉选项 |
| 必填 | `yolo_model` | `COMBO` | 下拉选项 |
| 必填 | `onnx_device` | `COMBO` | 下拉选项 |
| 输出 1 | `model` | `POSEMODEL` | — |

<a name="node-9"></a>

### Pose and Face Detection (V2)

工作流标识 `PoseAndFaceDetectionV2`　·　菜单 `WanAnimatePreprocess_V2`

```mermaid
flowchart LR
    N["Pose and Face Detection (V2)"]
    A["model · POSEMODEL<br/>images · IMAGE<br/>width · INT<br/>height · INT<br/>另有 61 项"] -->|必填| N
    B["bbox_override · BBOX<br/>landmark_overrides_json · STRING<br/>face_resize_filter · COMBO<br/>face_sr · COMBO<br/>另有 6 项"] -->|可选| N
    N -->|输出| Z["pose_data · POSEDATA<br/>face_images · IMAGE<br/>key_frame_body_points · STRING<br/>bboxes · BBOX<br/>另有 10 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `POSEMODEL` | — |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `width` | `INT` | 64 ～ 2048 |
| 必填 | `height` | `INT` | 64 ～ 2048 |
| 必填 | `detection_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `pose_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `use_clahe` | `BOOLEAN` | 布尔值 |
| 必填 | `clahe_clip_limit` | `FLOAT` | 0.5 ～ 8.0 |
| 必填 | `clahe_grid_size` | `INT` | 1 ～ 16 |
| 必填 | `detect_gamma` | `FLOAT` | 0.1 ～ 3.0 |
| 必填 | `detect_white_balance` | `BOOLEAN` | 布尔值 |
| 必填 | `detect_denoise` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `detect_sharpen` | `FLOAT` | 0.0 ～ 2.0 |
| 必填 | `detect_saturation` | `FLOAT` | 0.0 ～ 2.0 |
| 必填 | `use_blur_for_pose` | `BOOLEAN` | 布尔值 |
| 必填 | `blur_radius` | `INT` | 1 ～ 20 |
| 必填 | `blur_sigma` | `FLOAT` | 0.1 ～ 5.0 |
| 必填 | `use_face_smoothing` | `BOOLEAN` | 布尔值 |
| 必填 | `face_smoothing_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `use_constant_face_box` | `BOOLEAN` | 布尔值 |
| 必填 | `face_crop_scale` | `FLOAT` | 1.0 ～ 3.0 |
| 必填 | `face_box_size_px` | `INT` | 0 ～ 1024 |
| 必填 | `use_iris_smoothing` | `BOOLEAN` | 布尔值 |
| 必填 | `iris_smoothing_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `iris_smoothing_method` | `COMBO` | 下拉选项 |
| 必填 | `iris_one_euro_min_cutoff` | `FLOAT` | 0.05 ～ 10.0 |
| 必填 | `iris_one_euro_beta` | `FLOAT` | 0.0 ～ 5.0 |
| 必填 | `gaze_lock_eyes` | `BOOLEAN` | 布尔值 |
| 必填 | `gaze_lock_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `use_mediapipe_face` | `BOOLEAN` | 布尔值 |
| 必填 | `use_blendshape_gaze` | `BOOLEAN` | 布尔值 |
| 必填 | `gaze_one_euro_min_cutoff` | `FLOAT` | 0.05 ～ 10.0 |
| 必填 | `gaze_one_euro_beta` | `FLOAT` | 0.0 ～ 5.0 |
| 必填 | `gaze_max_yaw_deg` | `FLOAT` | 5.0 ～ 60.0 |
| 必填 | `gaze_max_pitch_deg` | `FLOAT` | 5.0 ～ 60.0 |
| 必填 | `crop_mode` | `COMBO` | 下拉选项 |
| 必填 | `frame0_cx` | `INT` | -1 ～ 8192 |
| 必填 | `frame0_cy` | `INT` | -1 ～ 8192 |
| 必填 | `frame0_size` | `INT` | 0 ～ 4096 |
| 必填 | `keyframes_json` | `STRING` | 文本 |
| 必填 | `smoothing_method` | `COMBO` | 下拉选项 |
| 必填 | `crop_one_euro_min_cutoff` | `FLOAT` | 0.05 ～ 10.0 |
| 必填 | `crop_one_euro_beta` | `FLOAT` | 0.0 ～ 5.0 |
| 必填 | `crop_gaussian_window` | `INT` | 3 ～ 51 |
| 必填 | `crop_safety_margin` | `FLOAT` | 1.0 ～ 2.0 |
| 必填 | `crop_size_one_euro_beta` | `FLOAT` | 0.0 ～ 2.0 |
| 必填 | `crop_containment_check` | `BOOLEAN` | 布尔值 |
| 必填 | `crop_containment_tolerance` | `INT` | 0 ～ 128 |
| 必填 | `auto_smoothing_method` | `COMBO` | 下拉选项 |
| 必填 | `preserve_face_aspect` | `BOOLEAN` | 布尔值 |
| 必填 | `force_eyes_open` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `eye_open_mode` | `COMBO` | 下拉选项 |
| 必填 | `eye_open_blink_ear` | `FLOAT` | 0.01 ～ 0.4 |
| 必填 | `eye_align_mode` | `COMBO` | 下拉选项 |
| 必填 | `eye_y_fraction` | `FLOAT` | 0.1 ～ 0.6 |
| 必填 | `face_cfg_scale` | `FLOAT` | 1.0 ～ 10.0 |
| 必填 | `gaze_engine` | `COMBO` | 下拉选项 |
| 必填 | `gaze_kalman_meas_std_deg` | `FLOAT` | 0.1 ～ 20.0 |
| 必填 | `gaze_kalman_process_std` | `FLOAT` | 0.05 ～ 5.0 |
| 必填 | `gaze_fps` | `FLOAT` | 1.0 ～ 240.0 |
| 必填 | `gaze_calibration_frame` | `INT` | -1 ～ 999999 |
| 必填 | `apply_gaze_to_face_image` | `COMBO` | 下拉选项 |
| 必填 | `au_amplify` | `FLOAT` | 1.0 ～ 1.5 |
| 必填 | `au_amplify_neutral_frame` | `INT` | 0 ～ 999999 |
| 必填 | `export_expression_coeffs` | `BOOLEAN` | 布尔值 |
| 可选 | `bbox_override` | `BBOX` | — |
| 可选 | `landmark_overrides_json` | `STRING` | 文本 |
| 可选 | `face_resize_filter` | `COMBO` | 下拉选项 |
| 可选 | `face_sr` | `COMBO` | 下拉选项 |
| 可选 | `face_sr_model` | `STRING` | 文本 |
| 可选 | `face_sr_stabilise` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `hires_images` | `IMAGE` | 图像批次 |
| 可选 | `retarget_image` | `IMAGE` | 图像批次 |
| 可选 | `use_flux` | `BOOLEAN` | 布尔值 |
| 可选 | `flux_kontext_path` | `STRING` | 文本 |
| 输出 1 | `pose_data` | `POSEDATA` | — |
| 输出 2 | `face_images` | `IMAGE` | 图像批次 |
| 输出 3 | `key_frame_body_points` | `STRING` | 文本 |
| 输出 4 | `bboxes` | `BBOX` | — |
| 输出 5 | `face_bboxes` | `BBOX` | — |
| 输出 6 | `iris_data` | `STRING` | 文本 |
| 输出 7 | `debug_image` | `IMAGE` | 图像批次 |
| 输出 8 | `right_pupil_xy` | `STRING` | 文本 |
| 输出 9 | `left_pupil_xy` | `STRING` | 文本 |
| 输出 10 | `lip_openness_ratio` | `FLOAT` | 浮点数 |
| 输出 11 | `restore_info` | `FACE_RESTORE_INFO` | — |
| 输出 12 | `face_cfg_scale` | `FLOAT` | 浮点数 |
| 输出 13 | `face_images_512` | `IMAGE` | 图像批次 |
| 输出 14 | `expression_coeffs_json` | `STRING` | 文本 |

<a name="node-10"></a>

### Wan-Animate Face Quality Check (V2)

工作流标识 `WanAnimateFaceQualityCheckV2`　·　菜单 `WanAnimatePreprocess_V2`

```mermaid
flowchart LR
    N["Wan-Animate Face Quality Check (V2)"]
    A["face_images · IMAGE<br/>blur_threshold · FLOAT<br/>min_eye_brightness · FLOAT<br/>auto_repair_bad_frames · BOOLEAN<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["face_images_repaired · IMAGE<br/>good_frame_ratio · FLOAT<br/>report_json · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `face_images` | `IMAGE` | 图像批次 |
| 必填 | `blur_threshold` | `FLOAT` | 0.0 ～ 5000.0 |
| 必填 | `min_eye_brightness` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `auto_repair_bad_frames` | `BOOLEAN` | 布尔值 |
| 必填 | `repair_strategy` | `COMBO` | 下拉选项 |
| 输出 1 | `face_images_repaired` | `IMAGE` | 图像批次 |
| 输出 2 | `good_frame_ratio` | `FLOAT` | 浮点数 |
| 输出 3 | `report_json` | `STRING` | 文本 |

[返回节点索引](../readme.md#catalog)　·　[下一页](ports-02.md)
