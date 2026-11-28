## What's new

- Dedicated MOSS and MiniMax H3 (video and image) conversion profiles.
- Preserve original precision of protected tensors in these profiles.
- Correct W6A8 ConvRot eligibility for rectangular linear layers.
- Extended W6A8 compatibility preflight and regression tests.
- Explicit rejection of incompatible checkpoints and empty conversions.

Conversion code synchronized with [upstream PR #7](https://github.com/abzaloff/forge-neo-converter/pull/7).

W6A8 remains experimental and requires a compatible comfy-kitchen build. Keep original checkpoints. Existing formats and profiles remain available.
