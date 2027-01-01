# Referensi scene & environment 3D (Godot 4.x)

Pendamping mendalam buat `godot-3d-essentials`.

Contents: Transform3D; Camera3D; Lampu; Environment & post-processing; Material; GridMap &
MeshLibrary; Baked lighting & probe.

## Transform3D

`Node3D` punya `Transform3D` = `Basis` (rotasi/scale 3x3) + `origin` (Vector3).

```gdscript
global_position = Vector3(1, 0, 2)
rotate_y(deg_to_rad(90))                 # rotate about local Y
rotation_degrees = Vector3(0, 45, 0)
look_at(target_global_pos, Vector3.UP)   # global-space orientation
transform = transform.translated_local(Vector3.FORWARD * 2.0)  # move along local -Z
basis = basis.orthonormalized()          # fix drift after many rotations
```

Konvensi 3D Godot: **-Z itu depan**, +Y atas, +X kanan.

## Camera3D

- `projection`: `PROJECTION_PERSPECTIVE` (fov) atau `PROJECTION_ORTHOGONAL` (size).
- `fov`, `near`, `far`, `current`, `make_current()`, `clear_current()`.
- `project_ray_origin(screen_pos)` / `project_ray_normal(screen_pos)` buat picking dari klik ke
  world (gabungkan dengan raycast physics).
- `unproject_position(world_pos)` → posisi layar (mis. health bar melayang).
- Buat follow/orbit, jadikan kamera child dari `Node3D` pivot dan putar pivotnya.

## Lampu

| Node | Peran | Properti utama |
|------|------|-----------|
| `DirectionalLight3D` | Matahari (sinar paralel) | `shadow_enabled`, `light_energy`, `directional_shadow_mode` |
| `OmniLight3D` | Lampu titik | `omni_range`, `light_energy`, `shadow_enabled` |
| `SpotLight3D` | Kerucut | `spot_range`, `spot_angle`, `shadow_enabled` |
| `AreaLight3D` (4.7+) | Persegi (layar, panel lampu) | `area_size`, `area_range`, `area_attenuation`, `area_texture` |

Umum: `light_color`, `light_energy`, `light_indirect_energy`, setting shadow bias.
Kebanyakan lampu yang menghasilkan bayangan bikin performa turun — bake lighting statis kalau bisa.
`AreaLight3D` lebih mahal dari lampu omni/spot: di Forward+ satu area light yang kelihatan nambah
biaya ke tiap objek yang di-render, dan renderer Compatibility nggak bisa menggambar bayangannya.
Simpan buat close-up dan target high-end.

## Environment & post-processing

`WorldEnvironment.environment` (resource `Environment`):

- **Background:** `BG_CLEAR_COLOR`, `BG_COLOR`, `BG_SKY` (dengan `Sky` +
  `ProceduralSkyMaterial`/`PanoramaSkyMaterial`).
- **Ambient:** `ambient_light_source` (sky/color/disabled), `ambient_light_color`,
  `ambient_light_energy`.
- **Tonemap:** `tonemap_mode` (`TONE_MAPPER_LINEAR`, `_REINHARDT`, `_FILMIC`, `_ACES`,
  `_AGX`), `tonemap_exposure`, `tonemap_white`.
- **Post:** `glow_enabled` (+ bloom/levels), `ssao_enabled`, `ssil_enabled`,
  `sdfgi_enabled` (GI real-time), `fog_enabled`/`volumetric_fog_enabled`,
  `adjustment_enabled` (brightness/contrast/saturation + color correction).

Resource `CameraAttributes` (Practical/Physical) menambah DOF, auto-exposure, dan kontrol exposure.
Assign ke `Camera3D.attributes` atau ke `camera_attributes` milik node `WorldEnvironment`, bukan ke
resource `Environment`.

Dukungan renderer (docs 4.7, "Overview of renderers"):

| Fitur | Compatibility | Mobile | Forward+ |
|---|---|---|---|
| SSAO | nggak | nggak | ya |
| SSIL, SSR, SDFGI, volumetric fog | nggak | nggak | ya |
| Fog, glow, tonemapping, adjustment | ya | ya | ya |

## Material

Field utama `StandardMaterial3D` (PBR): `albedo_color`/`albedo_texture`, `metallic`,
`roughness`, `normal_enabled`+`normal_texture`, `emission_enabled`+`emission`,
`transparency` (`TRANSPARENCY_ALPHA`/`ALPHA_SCISSOR`), `cull_mode`, `shading_mode`
(`SHADING_MODE_PER_PIXEL` / `UNSHADED`). Terapkan lewat `MeshInstance3D.material_override` (semua
surface) atau `set_surface_override_material(i, mat)` (per surface). `ORMMaterial3D` mengemas
occlusion/roughness/metallic ke satu texture.

## GridMap & MeshLibrary

1. Bangun scene yang tiap child-nya mesh + collision opsional; export sebagai `MeshLibrary`
   (Scene > Export As > MeshLibrary). Di 4.7+ ada editor `MeshLibrary` khusus (mirip editor
   `TileSet` 2D) yang bikin nambah dan ngedit item jauh lebih cepat.
2. Assign `MeshLibrary` ke `GridMap.mesh_library` dan set `cell_size`.
3. Gambar di editor, atau dari kode (di bawah). Orientasi diambil dari
   `GridMap.get_orthogonal_index_from_basis(basis)`.

```gdscript
func gridmap_calls(grid: GridMap, cell: Vector3i, item_id: int, orientation: int) -> void:
    grid.set_cell_item(cell, item_id, orientation)
    print(grid.get_cell_item(cell))          # -1 if empty (GridMap.INVALID_CELL_ITEM)
    print(grid.get_used_cells())
    var centre := grid.map_to_local(cell)    # cell -> local position of its centre
    print(grid.local_to_map(centre) == cell) # position -> cell
    grid.clear()
```

## Baked lighting & probe

- `LightmapGI` — bake GI statis jadi lightmap. Mesh yang di-bake butuh `gi_mode = GI_MODE_STATIC`
  (default) dan layer UV2; buat scene hasil import, set **Meshes > Light Baking** ke
  **Static Lightmaps** di dock Import lalu reimport.
- `ReflectionProbe` — pantulan cubemap lokal buat satu area.
- `VoxelGI` / `SDFGI` — GI dinamis (lebih berat). Pakai baked lightmap buat scene statis berkualitas
  rilis dan simpan GI real-time buat kebutuhan dinamis.
