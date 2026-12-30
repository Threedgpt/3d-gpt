# 3D GPT — AI Image-to-3D & Text-to-3D Model Generator

[![Website](https://img.shields.io/badge/Website-3dgpt.net-0ea5e9?style=for-the-badge)](https://3dgpt.net/)
[![Exports](https://img.shields.io/badge/Exports-GLB%20%7C%20OBJ%20%7C%20Binary%20STL-10b981?style=for-the-badge)](https://3dgpt.net/)
[![Languages](https://img.shields.io/badge/Languages-9%20Locales-6366f1?style=for-the-badge)](https://3dgpt.net/)

**Turn any photo (or 4-view reference sheet) or text prompt into a textured PBR 3D model in minutes — export GLB, OBJ, or binary STL.**

**[3D GPT](https://3dgpt.net/)** is a multi-engine online AI 3D model generator built for indie game developers, 3D printing makers (FDM & SLA resin), AR/WebGL creators, and e-commerce teams.

---

## Key Capabilities

- **Multi-Engine Switching in One Workspace:** Compare leading 3D generation models side-by-side — **Tripo 3D 3.5**, **Tripo P1**, **Hunyuan3D V3**, **Hunyuan 3.1 Rapid**, **Meshy 3D 7.5**, **Rodin 2.5**, **Seed3D 3.0**, and **TRELLIS 2**.
- **Flexible Inputs:** Single photo (`PNG` / `JPG` / `WEBP`), **4-view reference images** (front, right, back, left) for asymmetric props, or text prompts.
- **In-Browser 360° WebGL Inspection:** Toggle between **white-clay / wireframe topology** and **PBR textured shading** before downloading.
- **Production Export Formats:**
  - **GLB (Binary glTF 2.0):** Self-contained mesh + PBR maps (Albedo, Normal, Roughness/Metallic) for Blender, Unity (`glTFast`), Unreal Engine, Godot 4, Three.js, React Three Fiber, and Web AR.
  - **OBJ (Wavefront):** Clean base mesh exchange for ZBrush, Nomad Sculpt, Maya, and Cinema 4D retopology.
  - **Binary STL:** Compact triangle mesh ready for Bambu Studio, PrusaSlicer, Cura, Chitubox, and Lychee Slicer.
- **9 Native Languages:** English, Español, 日本語, 한국어, Português, Deutsch, 繁體中文, 简体中文, and Italiano.

---

## Supported Export Formats & Downstream Workflows

| Export Format | Best Downstream Tools | Typical Post-Processing |
| --- | --- | --- |
| **GLB** | Blender, Unity, Unreal Engine, Godot 4, Three.js, R3F, `<model-viewer>` | Decimate to 8k–30k tris, snap floor-center pivot (`Y = 0`), compress with `gltf-transform` (Meshopt + WebP/KTX2) |
| **OBJ** | ZBrush, Nomad Sculpt, Blender Sculpt, Maya, Cinema 4D | Purge loose islands, quad remesh, bake normal maps |
| **Binary STL** | Bambu Studio, PrusaSlicer, Cura, Chitubox, Lychee | Scale to exact mm, Blender `Voxel Remesh (0.1–0.2 mm)` for watertightness, flatten base `0.5–1.0 mm` |

---

## Quick Post-Export CLI Recipe (WebGL / Game Optimization)

After exporting a `.glb` from [3D GPT](https://3dgpt.net/), you can shrink raw payloads from 15–30 MB down to under 1.8 MB with a single `@gltf-transform/cli` command:

```bash
npx @gltf-transform/cli optimize raw-model.glb ready-model.glb \
  --compress meshopt \
  --texture-compress webp \
  --texture-size 1024
```

For headless Blender (`bpy`) batch cleanup (removing floating shards, snapping floor-center origin `Y = 0`, normalizing real-world meters, and clamping matte dielectric roughness), see [`scripts/clean_glb.py`](scripts/clean_glb.py) in this repository.

---

## Multi-Language Official Entry Points

| Language | Official URL |
| --- | --- |
| English (Default) | https://3dgpt.net/ |
| Español | https://3dgpt.net/es |
| 日本語 | https://3dgpt.net/ja |
| 한국어 | https://3dgpt.net/ko |
| Português (Brasil) | https://3dgpt.net/pt |
| Deutsch | https://3dgpt.net/de |
| 繁體中文 | https://3dgpt.net/zh-hant |
| 简体中文 | https://3dgpt.net/zh-hans |
| Italiano | https://3dgpt.net/it |

---

## Pricing & Free Trial Notes (December 2026)

- **Free Welcome Credits:** Signing in with a Google account grants **20 free welcome credits** (email-only registration does not include welcome credits; limited to 1 claim per person/browser/IP/Gmail, subject to a daily site-wide pool cap), which covers 1 **TRELLIS 2 (512 Fast)** image-to-3D run. Unpaid runs wait 2–5 minutes in the free queue. Verified email accounts can earn up to 20 additional credits per week via daily check-in.
- **Paid Plans & Commercial Rights:** Monthly plans (Starter $29.9 / Standard $49.9 / Premium $99.9), annual plans (from $8.3/month), and non-expiring credit packs ($29.9 / $99.9) skip the free queue and include **commercial licensing rights**.

---

## Contact & Resources

- **Official Website:** https://3dgpt.net/
- **Support:** support@3dgpt.net
- **License:** Helper scripts and documentation in this repository are released under the MIT License.
