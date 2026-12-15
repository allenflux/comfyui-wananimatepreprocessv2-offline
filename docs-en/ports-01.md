# WanAnimatePreprocessV2 · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `WanPose3DRefineNLFV2` · Menu `WanAnimatePreprocess/Pose`

![Wan Pose 3D Refine — NLF (V2) · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pose_data` | `POSEDATA` | — |
| Required | `images` | `IMAGE` | Image batch |
| Required | `nlf_model` | `COMBO` | Dropdown |
| Required | `device` | `COMBO` | `auto` / `cuda` / `cpu` |
| Required | `blend_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `temporal_smoothing` | `BOOLEAN` | Boolean |
| Required | `smoothing_min_cutoff` | `FLOAT` | 0.05 to 10.0 |
| Required | `smoothing_beta` | `FLOAT` | 0.0 to 5.0 |
| Required | `occlusion_fill` | `BOOLEAN` | Boolean |
| Output 1 | `pose_data` | `POSEDATA` | — |
| Output 2 | `info` | `STRING` | Text |

<a name="node-2"></a>

### Wan Face Controller 3D

Workflow ID `WanFaceController3DV2` · Menu `WanAnimatePreprocessV2/extras`

![Wan Face Controller 3D · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `pose_data` | `POSEDATA` | — |
| Optional | `images` | `IMAGE` | Image batch |
| Optional | `model` | `POSEMODEL` | — |
| Optional | `detection_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `pose_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `use_clahe` | `BOOLEAN` | Boolean |
| Optional | `detect_rescale` | `FLOAT` | 1.0 to 2.0 |
| Optional | `fallback_to_full_frame` | `BOOLEAN` | Boolean |
| Optional | `reference_pose_data` | `POSEDATA` | — |
| Optional | `fc3d_config_json` | `STRING` | Text |
| Optional | `landmark_overrides_json` | `STRING` | Text |
| Optional | `pose_overrides_json` | `STRING` | Text |
| Optional | `gaze_overrides_json` | `STRING` | Text |
| Output 1 | `pose_data` | `POSEDATA` | — |
| Output 2 | `info` | `STRING` | Text |
| Output 3 | `coeff_time_series_json` | `STRING` | Text |
| Output 4 | `preview_image` | `IMAGE` | Image batch |
| Output 5 | `overlay_video` | `IMAGE` | Image batch |
| Output 6 | `keyframes_csv` | `STRING` | Text |
| Output 7 | `pose_diff_json` | `STRING` | Text |
| Output 8 | `lp_rotate_pitch` | `FLOAT` | Float |
| Output 9 | `lp_rotate_yaw` | `FLOAT` | Float |
| Output 10 | `lp_rotate_roll` | `FLOAT` | Float |
| Output 11 | `lp_pupil_x` | `FLOAT` | Float |
| Output 12 | `lp_pupil_y` | `FLOAT` | Float |

<a name="node-3"></a>

### Wan Gaze — ETH-XGaze Post-Processor (V2)

Workflow ID `WanGazeETHXGazeV2` · Menu `WanAnimatePreprocessV2/extras`

![Wan Gaze — ETH-XGaze Post-Processor (V2) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pose_data` | `POSEDATA` | — |
| Required | `images` | `IMAGE` | Image batch |
| Required | `checkpoint` | `COMBO` | Dropdown |
| Optional | `checkpoint_path_override` | `STRING` | Text |
| Optional | `device` | `COMBO` | `auto` / `cuda` / `cpu` |
| Optional | `blend` | `FLOAT` | 0.0 to 1.0 |
| Optional | `batch_size` | `INT` | 1 to 64 |
| Output 1 | `pose_data` | `POSEDATA` | — |
| Output 2 | `info` | `STRING` | Text |

<a name="node-4"></a>

### Wan Pose Detect — YOLO + ViTPose (V2)

Workflow ID `WanPoseDetectViTPoseV2` · Menu `WanAnimatePreprocessV2/extras`

![Wan Pose Detect — YOLO + ViTPose (V2) · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `model` | `POSEMODEL` | — |
| Optional | `detection_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `pose_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `use_clahe` | `BOOLEAN` | Boolean |
| Optional | `use_blur_for_pose` | `BOOLEAN` | Boolean |
| Optional | `blur_radius` | `INT` | 0 to 32 |
| Optional | `blur_sigma` | `FLOAT` | 0.0 to 8.0 |
| Optional | `rescale` | `FLOAT` | 1.0 to 2.0 |
| Optional | `fallback_to_full_frame` | `BOOLEAN` | Boolean |
| Output 1 | `pose_data` | `POSEDATA` | — |
| Output 2 | `info` | `STRING` | Text |

<a name="node-5"></a>

### Wan Pose Format Convert — OP18 → BODY-25 / COCO-17 / MP-33 (V2)

Workflow ID `WanPoseFormatConvertV2` · Menu `WanAnimatePreprocessV2/extras`

![Wan Pose Format Convert — OP18 → BODY-25 / COCO-17 / MP-33 (V2) · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pose_data` | `POSEDATA` | — |
| Required | `target_format` | `COMBO` | Dropdown |
| Optional | `use_metas` | `COMBO` | Dropdown |
| Optional | `emit_face` | `BOOLEAN` | Boolean |
| Optional | `emit_hands` | `BOOLEAN` | Boolean |
| Output 1 | `pose_data` | `POSEDATA` | — |
| Output 2 | `pose_keypoint` | `POSE_KEYPOINT` | — |
| Output 3 | `info` | `STRING` | Text |

<a name="node-6"></a>

### Depth + Pose + Canny Combined (V2)

Workflow ID `DepthPoseCannyCombinedV2` · Menu `WanAnimatePreprocess_V2`

![Depth + Pose + Canny Combined (V2) · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `enable_depth` | `BOOLEAN` | Boolean |
| Required | `enable_pose` | `BOOLEAN` | Boolean |
| Required | `enable_canny` | `BOOLEAN` | Boolean |
| Required | `canny_threshold1` | `INT` | 0 to 500 |
| Required | `canny_threshold2` | `INT` | 0 to 500 |
| Required | `canny_aperture` | `COMBO` | Dropdown |
| Required | `depth_colorize` | `BOOLEAN` | Boolean |
| Required | `depth_invert` | `BOOLEAN` | Boolean |
| Required | `pose_detection_threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `pose_draw_threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `combined_layout` | `COMBO` | Dropdown |
| Required | `depth_backend` | `COMBO` | Dropdown |
| Required | `enable_normal` | `BOOLEAN` | Boolean |
| Required | `normal_strength` | `FLOAT` | 0.1 to 10.0 |
| Required | `blend_mode` | `COMBO` | `none` / `weighted_avg` / `screen` / `linear_dodge` / `max` / `multiply` / `overlay` / `channel_split` |
| Required | `depth_weight` | `FLOAT` | 0.0 to 4.0 |
| Required | `pose_weight` | `FLOAT` | 0.0 to 4.0 |
| Required | `canny_weight` | `FLOAT` | 0.0 to 4.0 |
| Required | `normal_weight` | `FLOAT` | 0.0 to 4.0 |
| Optional | `external_depth_map` | `IMAGE` | Image batch |
| Optional | `damodel_v2` | `DAMODEL` | — |
| Optional | `da3_model` | `DA3MODEL` | — |
| Optional | `depthcrafter_model` | `DEPTHCRAFTER_MODEL` | — |
| Optional | `depth_pro_model` | `DEPTH_PRO_MODEL` | — |
| Optional | `posemodel` | `POSEMODEL` | — |
| Optional | `external_pose_map` | `IMAGE` | Image batch |
| Optional | `depthcrafter_steps` | `INT` | 1 to 100 |
| Optional | `depthcrafter_guidance` | `FLOAT` | 0.1 to 10.0 |
| Optional | `depthcrafter_window` | `INT` | 1 to 200 |
| Optional | `depthcrafter_overlap` | `INT` | 0 to 100 |
| Output 1 | `depth_map` | `IMAGE` | Image batch |
| Output 2 | `pose_map` | `IMAGE` | Image batch |
| Output 3 | `canny_map` | `IMAGE` | Image batch |
| Output 4 | `normal_map` | `IMAGE` | Image batch |
| Output 5 | `combined_map` | `IMAGE` | Image batch |
| Output 6 | `blended_map` | `IMAGE` | Image batch |

<a name="node-7"></a>

### Draw ViT Pose (V2)

Workflow ID `DrawViTPoseV2` · Menu `WanAnimatePreprocess_V2`

![Draw ViT Pose (V2) · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pose_data` | `POSEDATA` | — |
| Required | `width` | `INT` | 64 to 2048 |
| Required | `height` | `INT` | 64 to 2048 |
| Required | `retarget_padding` | `INT` | 0 to 512 |
| Required | `body_stick_width` | `INT` | -1 to 20 |
| Required | `hand_stick_width` | `INT` | -1 to 20 |
| Required | `draw_head` | `BOOLEAN` | Boolean |
| Required | `pose_draw_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `draw_iris` | `BOOLEAN` | Boolean |
| Optional | `draw_gaze` | `BOOLEAN` | Boolean |
| Optional | `iris_radius` | `INT` | 1 to 20 |
| Optional | `gaze_arrow_len` | `INT` | 4 to 200 |
| Optional | `iris_min_confidence` | `FLOAT` | 0.0 to 1.0 |
| Optional | `iris_color` | `COMBO` | Dropdown |
| Optional | `face_images` | `IMAGE` | Image batch |
| Optional | `face_cfg_scale` | `FLOAT` | Connected input |
| Optional | `enforce_512_face` | `BOOLEAN` | Boolean |
| Optional | `reference_expression_coeffs_json` | `STRING` | Text |
| Optional | `segment_length` | `INT` | 1 to 100000 |
| Optional | `top_k_aus` | `INT` | 1 to 52 |
| Optional | `apply_pose_edits_to_face` | `COMBO` | Dropdown |
| Output 1 | `pose_images` | `IMAGE` | Image batch |
| Output 2 | `face_video` | `IMAGE` | Image batch |
| Output 3 | `face_cfg_scale` | `FLOAT` | Float |
| Output 4 | `critic_report_json` | `STRING` | Text |
| Output 5 | `worst_aus_csv` | `STRING` | Text |
| Output 6 | `overall_mae` | `FLOAT` | Float |

<a name="node-8"></a>

### ONNX Detection Model Loader (V2)

Workflow ID `OnnxDetectionModelLoaderV2` · Menu `WanAnimatePreprocess_V2`

![ONNX Detection Model Loader (V2) · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vitpose_model` | `COMBO` | Dropdown |
| Required | `yolo_model` | `COMBO` | Dropdown |
| Required | `onnx_device` | `COMBO` | Dropdown |
| Output 1 | `model` | `POSEMODEL` | — |

<a name="node-9"></a>

### Pose and Face Detection (V2)

Workflow ID `PoseAndFaceDetectionV2` · Menu `WanAnimatePreprocess_V2`

![Pose and Face Detection (V2) · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `POSEMODEL` | — |
| Required | `images` | `IMAGE` | Image batch |
| Required | `width` | `INT` | 64 to 2048 |
| Required | `height` | `INT` | 64 to 2048 |
| Required | `detection_threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `pose_threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `use_clahe` | `BOOLEAN` | Boolean |
| Required | `clahe_clip_limit` | `FLOAT` | 0.5 to 8.0 |
| Required | `clahe_grid_size` | `INT` | 1 to 16 |
| Required | `detect_gamma` | `FLOAT` | 0.1 to 3.0 |
| Required | `detect_white_balance` | `BOOLEAN` | Boolean |
| Required | `detect_denoise` | `FLOAT` | 0.0 to 1.0 |
| Required | `detect_sharpen` | `FLOAT` | 0.0 to 2.0 |
| Required | `detect_saturation` | `FLOAT` | 0.0 to 2.0 |
| Required | `use_blur_for_pose` | `BOOLEAN` | Boolean |
| Required | `blur_radius` | `INT` | 1 to 20 |
| Required | `blur_sigma` | `FLOAT` | 0.1 to 5.0 |
| Required | `use_face_smoothing` | `BOOLEAN` | Boolean |
| Required | `face_smoothing_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `use_constant_face_box` | `BOOLEAN` | Boolean |
| Required | `face_crop_scale` | `FLOAT` | 1.0 to 3.0 |
| Required | `face_box_size_px` | `INT` | 0 to 1024 |
| Required | `use_iris_smoothing` | `BOOLEAN` | Boolean |
| Required | `iris_smoothing_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `iris_smoothing_method` | `COMBO` | Dropdown |
| Required | `iris_one_euro_min_cutoff` | `FLOAT` | 0.05 to 10.0 |
| Required | `iris_one_euro_beta` | `FLOAT` | 0.0 to 5.0 |
| Required | `gaze_lock_eyes` | `BOOLEAN` | Boolean |
| Required | `gaze_lock_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `use_mediapipe_face` | `BOOLEAN` | Boolean |
| Required | `use_blendshape_gaze` | `BOOLEAN` | Boolean |
| Required | `gaze_one_euro_min_cutoff` | `FLOAT` | 0.05 to 10.0 |
| Required | `gaze_one_euro_beta` | `FLOAT` | 0.0 to 5.0 |
| Required | `gaze_max_yaw_deg` | `FLOAT` | 5.0 to 60.0 |
| Required | `gaze_max_pitch_deg` | `FLOAT` | 5.0 to 60.0 |
| Required | `crop_mode` | `COMBO` | Dropdown |
| Required | `frame0_cx` | `INT` | -1 to 8192 |
| Required | `frame0_cy` | `INT` | -1 to 8192 |
| Required | `frame0_size` | `INT` | 0 to 4096 |
| Required | `keyframes_json` | `STRING` | Text |
| Required | `smoothing_method` | `COMBO` | Dropdown |
| Required | `crop_one_euro_min_cutoff` | `FLOAT` | 0.05 to 10.0 |
| Required | `crop_one_euro_beta` | `FLOAT` | 0.0 to 5.0 |
| Required | `crop_gaussian_window` | `INT` | 3 to 51 |
| Required | `crop_safety_margin` | `FLOAT` | 1.0 to 2.0 |
| Required | `crop_size_one_euro_beta` | `FLOAT` | 0.0 to 2.0 |
| Required | `crop_containment_check` | `BOOLEAN` | Boolean |
| Required | `crop_containment_tolerance` | `INT` | 0 to 128 |
| Required | `auto_smoothing_method` | `COMBO` | Dropdown |
| Required | `preserve_face_aspect` | `BOOLEAN` | Boolean |
| Required | `force_eyes_open` | `FLOAT` | 0.0 to 1.0 |
| Required | `eye_open_mode` | `COMBO` | Dropdown |
| Required | `eye_open_blink_ear` | `FLOAT` | 0.01 to 0.4 |
| Required | `eye_align_mode` | `COMBO` | Dropdown |
| Required | `eye_y_fraction` | `FLOAT` | 0.1 to 0.6 |
| Required | `face_cfg_scale` | `FLOAT` | 1.0 to 10.0 |
| Required | `gaze_engine` | `COMBO` | Dropdown |
| Required | `gaze_kalman_meas_std_deg` | `FLOAT` | 0.1 to 20.0 |
| Required | `gaze_kalman_process_std` | `FLOAT` | 0.05 to 5.0 |
| Required | `gaze_fps` | `FLOAT` | 1.0 to 240.0 |
| Required | `gaze_calibration_frame` | `INT` | -1 to 999999 |
| Required | `apply_gaze_to_face_image` | `COMBO` | Dropdown |
| Required | `au_amplify` | `FLOAT` | 1.0 to 1.5 |
| Required | `au_amplify_neutral_frame` | `INT` | 0 to 999999 |
| Required | `export_expression_coeffs` | `BOOLEAN` | Boolean |
| Optional | `bbox_override` | `BBOX` | — |
| Optional | `landmark_overrides_json` | `STRING` | Text |
| Optional | `face_resize_filter` | `COMBO` | Dropdown |
| Optional | `face_sr` | `COMBO` | Dropdown |
| Optional | `face_sr_model` | `STRING` | Text |
| Optional | `face_sr_stabilise` | `FLOAT` | 0.0 to 1.0 |
| Optional | `hires_images` | `IMAGE` | Image batch |
| Optional | `retarget_image` | `IMAGE` | Image batch |
| Optional | `use_flux` | `BOOLEAN` | Boolean |
| Optional | `flux_kontext_path` | `STRING` | Text |
| Output 1 | `pose_data` | `POSEDATA` | — |
| Output 2 | `face_images` | `IMAGE` | Image batch |
| Output 3 | `key_frame_body_points` | `STRING` | Text |
| Output 4 | `bboxes` | `BBOX` | — |
| Output 5 | `face_bboxes` | `BBOX` | — |
| Output 6 | `iris_data` | `STRING` | Text |
| Output 7 | `debug_image` | `IMAGE` | Image batch |
| Output 8 | `right_pupil_xy` | `STRING` | Text |
| Output 9 | `left_pupil_xy` | `STRING` | Text |
| Output 10 | `lip_openness_ratio` | `FLOAT` | Float |
| Output 11 | `restore_info` | `FACE_RESTORE_INFO` | — |
| Output 12 | `face_cfg_scale` | `FLOAT` | Float |
| Output 13 | `face_images_512` | `IMAGE` | Image batch |
| Output 14 | `expression_coeffs_json` | `STRING` | Text |

<a name="node-10"></a>

### Wan-Animate Face Quality Check (V2)

Workflow ID `WanAnimateFaceQualityCheckV2` · Menu `WanAnimatePreprocess_V2`

![Wan-Animate Face Quality Check (V2) · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `face_images` | `IMAGE` | Image batch |
| Required | `blur_threshold` | `FLOAT` | 0.0 to 5000.0 |
| Required | `min_eye_brightness` | `FLOAT` | 0.0 to 1.0 |
| Required | `auto_repair_bad_frames` | `BOOLEAN` | Boolean |
| Required | `repair_strategy` | `COMBO` | Dropdown |
| Output 1 | `face_images_repaired` | `IMAGE` | Image batch |
| Output 2 | `good_frame_ratio` | `FLOAT` | Float |
| Output 3 | `report_json` | `STRING` | Text |

[Node index](nodes.md) · [Next](ports-02.md)
