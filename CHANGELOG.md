# Changelog

## v1.0.2 — Experimental pre-release (2026-11-28)

- Add dedicated MOSS and MiniMax H3 (video and image) model profiles with main-block projection allowlists and source dtype preservation.
- Fix W6A8 rectangular layer eligibility and extend preflight coverage to multiple output widths.
- Reject mismatched profiles and conversions with no compatible layers without writing output.
- Include regression tests for model profiles, rectangular W6A8 export, and optional real CUDA integration.
- Synchronize conversion changes accepted in upstream PR #7. W6A8 remains experimental.

## v1.0.1 — Experimental pre-release (2026-11-25)

- Native packed W6A8 ConvRot export with compatibility preflight and explicit errors.
- Merge upstream ConvRot layer coverage, INT8 fallbacks, SeedVR profile overrides and regression tests.
- Initial W6A8 implementation tested only on Qwen-Image 2.1. Merged implementation not yet retested on GPU; other model architectures untested.

## v1.0.0 — First public release (2026-11-14)

- Native **Converter** tab in Forge Neo with model and text encoder modes.
- Model conversion targets: NVFP4, FP8, MXFP8, INT8, INT8 ConvRot, INT4 ConvRot, W4A8 ConvRot, FP16 and FP32 (subject to installed comfy-kitchen support).
- Precision-protected text encoder conversions and architecture-aware model profiles.
- Forge Neo-compatible mixed precision metadata for converted safetensors.
- Scans model and encoder folders, including configured directories and junctions, with progress/error logs.
- Original implementation and model profiles adapted from the MIT-licensed Starnodes Model Converter.

> First tagged GitHub release of the existing Forge Neo Converter source. No changes to the conversion engine in this release preparation.
