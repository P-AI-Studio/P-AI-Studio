# PAI Studio

Local-first real-time AI video, image, and game media tools built for low latency, temporal stability, and clean output without ringing artifacts.

## Projects

| Project | Domain | Stack | Status |
| --- | --- | --- | --- |
| **[PAI-EdgeSPAN](https://github.com/P-AI-Studio/PAI-EdgeSPAN)** | Real-time 2x Super-Resolution & 1x Restoration (Real & Anime) | `mpv` GLSL (`<4ms` @RTX 5070 Ti), WebGL 2, ONNX / TensorRT | v1.0.0 Ready |
| **P.AI Image Studio** | Standalone local-first desktop AI image workflow | PyTorch, Windows | Private Preview |

## Design Focus

- **Anti-ringing first:** Bounded edge overshoot (`Halo`) and frame-to-frame stability for live video and interactive games.
- **Hardware-matched tiers:** Structural re-parameterization (`RepConv` fused at export) from `23.8K` to `920K` desktop parameters.
- **Zero-dependency browser/NW.js runtime:** Pure WebGL 2 (`RGBA16F`, pre-baked FBOs, 4-MRT) with adaptive `1080p` / `1440p` / `4K` presentation.

## Licensing

Desktop model weights and shaders are released under **CC-BY-NC-4.0** (with an indie-game grant for bundled WebGL 2 kit weights under \$50,000/yr gross revenue). Engine JavaScript code is licensed under **MIT**. For commercial licensing inquiries, open a GitHub Discussion or contact PAI Studio.
