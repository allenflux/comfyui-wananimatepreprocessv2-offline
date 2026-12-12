# Packaging & Hardening Summary — `comfyui-wananimatepreprocessv2-offline`

| Field | Value |
| --- | --- |
| Package Name | `comfyui-wananimatepreprocessv2-offline` |
| Version | `1.10.3` |
| PublisherId | `thirdparty` |
| Upstream Source | `https://github.com/Likhith-24/ComfyUI-WanAnimatePreprocessV2.git` (`unknown`) |
| Python Files Modified | `4` / `58` |
| OOM Preflight Call Sites Guarded | `8` |
| HuggingFace Calls Hardened (`local_files_only=True`) | `2` |
| Runtime `pip` Calls Neutralized | `0` |
| `torch.cuda.empty_cache()` Guarded | `2` |
| Top-Level `PromptServer.instance` Guarded | `0` |
| Remote Web Assets Localized | `all local / no remote runtime assets` |
| Built-in Offline Fallbacks | `none required` |
| Non-Runtime Bloat / Cache Files Stripped | `1` |
| Syntax Check (`compile` all `.py`) | **PASS** (`0` compiled, `0` pre-existing upstream non-Py3 skipped) |
| Public Safety Scan | **PASS** (0 internal paths/domains/tokens) |
| Live ComfyUI Acceptance | Deferred to batch real-GPU-host verification |
