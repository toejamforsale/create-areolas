GeoVein Config Resource Pack

This folder is automatically loaded by GeoVein.

Use this folder for custom textures and item models.

Example structure:

config/geovein/resource_pack/
└─ assets/
   └─ geovein/
      ├─ textures/
      │  └─ item/
      │     ├─ ore_chunks/
      │     │  └─ emerald/
      │     │     ├─ poor.png
      │     │     ├─ common.png
      │     │     ├─ rich.png
      │     │     └─ native.png
      │     └─ ore_billets/
      │        └─ emerald.png
      └─ models/
         └─ item/
            ├─ ore_chunk.json
            ├─ ore_billet.json
            ├─ ore_chunks/
            │  └─ emerald/
            │     ├─ poor.json
            │     ├─ common.json
            │     ├─ rich.json
            │     └─ native.json
            └─ ore_billets/
               └─ emerald.json

To add a new ore texture, you still need:
- PNG textures
- item model JSON files
- ore_chunk.json custom_model_data overrides
- ore_billet.json custom_model_data override

This resource pack is client-side.
Ore definitions still go in:

config/geovein/ore_definitions/
