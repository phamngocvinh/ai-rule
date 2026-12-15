---
trigger: model_decision
description: Required before generating/editing images (always provide a ready-to-copy Gemini Nano Banana prompt with supported aspect ratios, no confirmation needed) or processing raw Gemini images (watermark removal).
---

# Image Generation (Nano Banana)

- **Always Provide Prompt:** When creating or editing images, do not ask to invoke `image-generator` (unless explicitly requested). Always output a complete, copy-paste-ready prompt for **Gemini Nano Banana** covering subject, art style, composition/aspect ratio, lighting/color, and project art-style constraints.
- **Supported Aspect Ratios:** Use only `1:1`, `9:16`, `3:4`, `4:3`, or `16:9` (pick the best fit for the project/context).
- **Raw Image Post-Processing:** Before using raw Gemini Nano Banana images in a project, check and cleanly remove the bottom-right Gemini watermark (prefer existing project scripts if available) without damaging the main subject/composition.
