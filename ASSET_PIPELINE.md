# Asset pipeline
Reference -> licence/provenance -> modular Blender source -> glTF/GLB -> import -> LOD/collision -> mobile material -> profiler test -> acceptance.
Start with reusable wall, corner, window, door, roof, pavement, curb and street-furniture kit. Shared UV trim sheets and generic material variants; bake detail to normal/AO where worthwhile. Use 512/1024 texture sources for routine mobile exports, 2048 only when measured need; retain source resolution separately.
Naming: category_asset_variant_lod; metres, consistent pivots, no duplicated material instances. Use deterministic generation seed and manifest. Inspect seams, normals, bounds, collision, LOD transitions and compressed texture artifacts. Preserve original sources outside APK.
Manifest fields: asset_id, source_url, author, licence, attribution, retrieval_date, source_hash, export_hash, triangle_counts, texture_dimensions, material_count, acceptance_status. Reject unclear licences.
