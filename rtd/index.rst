3D GPT Asset Pipeline Documentation
===================================

`3D GPT <https://3dgpt.net/>`_ is an online AI image-to-3D and text-to-3D model generator for game developers, 3D printing enthusiasts, AR creators, and e-commerce teams. Upload a single photo (or 4-view references) or enter a text prompt to create textured PBR 3D meshes with leading engines including Tripo 3D 3.5, Tripo P1, Hunyuan3D V3, Hunyuan 3.1 Rapid, Meshy 3D 7.5, Rodin 2.5, Seed3D 3.0, and TRELLIS 2, then export GLB, OBJ, or binary STL.

Quick Links
-----------

- Official web app: `https://3dgpt.net/ <https://3dgpt.net/>`_
- Source repository: `Threedgpt/3d-gpt <https://github.com/Threedgpt/3d-gpt>`_
- Browser GLB/STL budget inspector: `3D Mesh Budget <https://threedgpt.github.io/3d-mesh-budget/>`_

Recommended Export Targets
--------------------------

WebGL, Three.js, and AR (GLB)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Export format: **GLB (glTF 2.0 binary)** with PBR textures (baseColor, metallicRoughness, normal).
- Target triangle budget: 15,000 to 50,000 triangles for hero props; under 15,000 for secondary objects.
- Compression: run ``gltf-transform optimize input.glb output.glb --texture-compress webp`` before deploying to a CDN.

Game Engines (Unity, Unreal, Godot)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Export format: **GLB** (Unity via glTFast, Unreal 5 glTF Importer, native Godot 4) or **OBJ** for DCC retopology in Blender.
- Always inspect wireframe topology and PBR materials in the browser preview before exporting.

3D Printing (FDM & SLA Slicers)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Export format: **Binary STL**.
- Verify watertight manifold geometry, scale in millimeters, and minimum wall thickness (>= 1.2 mm for 0.4 mm FDM nozzles) in PrusaSlicer, Bambu Studio, or Chitubox.

Pricing & Free Welcome Credits
------------------------------

3D GPT uses a freemium model: signing in with a Google account grants 20 welcome credits (enough for 1 TRELLIS 2 512 Fast image-to-3D run in the free queue, which takes 2–5 minutes). Verified accounts can also claim up to 20 additional credits per week via daily check-in, and paid subscription plans or one-time credit packs skip the free queue and include commercial licensing.

Supported Languages
-------------------

3D GPT natively supports 9 languages:

- English: `https://3dgpt.net/ <https://3dgpt.net/>`_
- Spanish: `https://3dgpt.net/es <https://3dgpt.net/es>`_
- Japanese: `https://3dgpt.net/ja <https://3dgpt.net/ja>`_
- Korean: `https://3dgpt.net/ko <https://3dgpt.net/ko>`_
- Portuguese: `https://3dgpt.net/pt <https://3dgpt.net/pt>`_
- German: `https://3dgpt.net/de <https://3dgpt.net/de>`_
- Traditional Chinese: `https://3dgpt.net/zh-hant <https://3dgpt.net/zh-hant>`_
- Simplified Chinese: `https://3dgpt.net/zh-hans <https://3dgpt.net/zh-hans>`_
- Italian: `https://3dgpt.net/it <https://3dgpt.net/it>`_
