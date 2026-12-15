# Research pass 02 — asset automation and streaming
2026-12-15. Verified documentation, not implemented.

- https://docs.ambientcg.com/license/ — CC0 materials/models; add alongside Poly Haven. https://docs.ambientcg.com/api/v2/full_json/ — asset metadata API; cache provenance and avoid bulk downloads until a specific asset is needed.
- https://docs.blender.org/manual/en/5.0/addons/import_export/scene_gltf2.html — glTF export pipeline. Pin Blender version; use predictable PBR inputs and inspect exported normal maps/materials. Do not assume Blender procedural shader nodes transfer.
- https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/import_configuration.html — use importer options and inherited scenes; avoid custom importer unless required.
- https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/advanced_import_settings.html — tune generated LODs and check silhouettes.
- https://docs.godotengine.org/en/stable/classes/class_resourceimportertexture.html — VRAM compression trades image quality and import time for lower runtime memory; compare ASTC/ETC2 support and artifacts on target device.
- https://docs.godotengine.org/en/stable/tutorials/io/background_loading.html — request resources on background threads; poll status before retrieving, because retrieving prematurely blocks. Budget scene attachment and collision creation separately.

## Implementation order
1. Make one original facade kit with shared UVs and material families.
2. Export GLB variants from deterministic seed; preserve sources outside game package.
3. Use engine import settings to produce LODs and texture variants.
4. Validate materials, mesh counts, file size and provenance with offline scripts.
5. Compare separate objects vs spatially bounded instancing in synthetic benchmark.
6. Test asynchronous loading and bounded cache with repeat traversal of fictional scenes.
7. Approve art kit only after runtime measurements.

No source images, assets or geographic datasets have been downloaded. No precise real-world combat layouts or private floor plans are required.
