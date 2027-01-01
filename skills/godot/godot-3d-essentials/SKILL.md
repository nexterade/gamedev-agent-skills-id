---
name: godot-3d-essentials
description: >
  Godot 4 3D scene setup: Camera3D, lights, WorldEnvironment (sky, ambient, tonemap, fog),
  StandardMaterial3D, GridMap and local vs global transforms, with a headless scene check. Use
  when a 3D scene renders black or washed out, a mesh is invisible, or a child rotates on the
  wrong axis. Not for spatial shaders (`godot-shaders`), bodies and raycasts (`godot-physics`) or
  camera feel (`camera-systems`).
---

# Godot 3D Essentials (4.x)

Rakit scene 3D yang menampilkan apa yang seharusnya di game yang berjalan: kamera aktif, lampu
sungguhan, environment, material, dan blockout GridMap. Targetnya **Godot 4.8**; baca
`config/features` dan `rendering/renderer/rendering_method` di `project.godot` dulu, karena
Forward+, Mobile, dan Compatibility beda dalam apa yang mereka gambar.

## Alur kerja

1. **Cek renderer** (`rendering/renderer/rendering_method`: `forward_plus`, `mobile`, atau
   `gl_compatibility`). Mobile dan Compatibility (web, low-end) nggak punya SDFGI, SSIL,
   screen-space reflection, atau volumetric fog, dan Mobile juga nggak punya SSAO, jadi jangan
   bangun tampilan yang bergantung ke situ buat target tersebut. Referensi punya tabel renderer.
2. **Satu `Camera3D` aktif per viewport.** Set `current = true` di kamera yang kamu mau. Konvensi
   Godot: -Z ke depan, +Y ke atas.
3. **Terangi scene di dalam scene itu sendiri.** Preview sun dan preview environment di viewport
   editor (tombol toolbar) nggak ada saat runtime. Tambahkan `DirectionalLight3D` dan
   `WorldEnvironment` ke main scene, atau set `rendering/environment/defaults/default_environment`.
4. **Atur `Environment`:** background (sky atau warna), sumber ambient, tonemapper, lalu efek post.
   Pilih tonemapper sebelum nyetel energi lampu atau glow.
5. **Material:** `StandardMaterial3D` di `MeshInstance3D.material_override` (semua surface) atau
   `set_surface_override_material(i, mat)`; `ShaderMaterial` buat tampilan custom.
6. **Blockout pakai `GridMap`** dan `MeshLibrary`.
7. **Verifikasi sebelum selesai** (path relatif terhadap folder skill ini):
   - Kalau `godot-nodes-scenes` terpasang, jalankan `python3 ../godot-nodes-scenes/scripts/check_godot_project.py <project>`
     dan benerin semua `ERROR`.
   - Jalankan `godot --headless --path <project> --script <this skill>/assets/check_3d_scene.gd -- res://level.tscn`
     (tanpa argumen scene artinya main scene). Nggak butuh GPU dan exit 1 kalau nggak ada kamera
     aktif, nggak ada yang menerangi mesh, background sky nggak punya `Sky`, atau sebuah mesh
     disembunyikan oleh `cull_mask` kamera, ada di belakang kamera, atau lewat `far`.
   - Buat lihat frame tanpa GPU, render secara software pakai Movie Maker:
     `xvfb-run -a godot --path <project> --rendering-driver opengl3 --write-movie shots/f.png --quit-after 3 res://level.tscn`
     menulis `shots/f00000000.png` dan seterusnya, yang bisa kamu buka dan periksa. Ini menggambar
     dengan renderer Compatibility, jadi buat menilai tampilan Forward+, minta screenshot ke user.

## Patterns

### 1. Matahari dan environment dari kode

```gdscript
func _ready() -> void:
    var sun := DirectionalLight3D.new()
    sun.rotation_degrees = Vector3(-50, -30, 0)   # pointing down: -X tilt
    sun.shadow_enabled = true
    add_child(sun)

    var env := Environment.new()
    env.background_mode = Environment.BG_SKY
    env.sky = Sky.new()
    env.sky.sky_material = ProceduralSkyMaterial.new()
    env.ambient_light_source = Environment.AMBIENT_SOURCE_SKY
    env.tonemap_mode = Environment.TONE_MAPPER_AGX
    var world_env := WorldEnvironment.new()
    world_env.environment = env
    add_child(world_env)
```

Cuma satu `WorldEnvironment` yang berlaku per world: yang pertama tetap pegang kendali dan yang
belakangan diabaikan tanpa pesan runtime (editor menampilkan warning di node).

### 2. Material dari kode

```gdscript
func tint(mesh: MeshInstance3D, color: Color) -> void:
    var mat := StandardMaterial3D.new()
    mat.albedo_color = color
    mat.roughness = 0.6
    mesh.material_override = mat   # wins over surface and mesh materials
```

### 3. Isi GridMap dari kode

```gdscript
@onready var grid: GridMap = $GridMap   # mesh_library and cell_size set on the node

func build_floor(width: int, depth: int, item_id: int) -> void:
    for x in width:
        for z in depth:
            grid.set_cell_item(Vector3i(x, 0, z), item_id)   # -1 clears a cell
```

## Gotchas

- **Bagus di editor, gelap atau datar di game** → selama ini preview sun dan environment editor yang
  menerangi. Taruh lampu dan `WorldEnvironment` di scene.
- **Mesh hitam** → nggak ada yang meneranginya. Tanpa `Environment`, Forward+ dan Mobile masih
  nambah ambient datar dari `rendering/environment/defaults/default_clear_color`, tapi
  Compatibility nggak nambah apa-apa, jadi scene yang sama abu-abu redup di desktop dan hitam di
  web. `Environment` dengan ambient `Disabled` atau background warna hitam efeknya sama.
- **Layar abu-abu polos** → nggak ada kamera aktif, jadi yang kelihatan cuma clear color; atau
  kameranya ada di dalam mesh, yang back face-nya di-cull.
- **Kamera yang salah yang render** → kamera di sub-scene yang di-instance juga punya
  `current = true`. Nyalakan `current` di satu kamera aja, atau panggil `make_current()` setelah
  scene di-load.
- **Ada mesh yang hilang** → `layers`-nya nggak overlap dengan `cull_mask` kamera, jaraknya lewat
  `far`, atau mesh hasil import normalnya kebalik (coba `cull_mode = CULL_DISABLED` buat ngetes).
- **`look_at()` error dan nggak ngapa-ngapain** → targetnya sama dengan posisi node, up vector
  sejajar dengan arah pandang (lihat lurus ke bawah dengan `Vector3.UP`), atau node-nya belum ada
  di tree; pakai `look_at_from_position()` sebelum `add_child()`.
- **Ketuker lokal vs global** → `position`/`rotation` relatif ke parent; `look_at()` dan
  `global_position` itu world space.
- **Scale nggak seragam merusak collision dan lampu** → scale resource mesh-nya atau pakai scale
  seragam di body.
- **Highlight pudar atau terbakar** → tonemapper-nya `Linear` (tanpa tonemapping) atau threshold glow
  rendah; ganti ke AgX atau Filmic dan turunkan `glow_intensity`.
- **GridMap nggak naruh apa-apa** → `MeshLibrary` belum di-assign, atau item id-nya nggak ada di
  situ.

## References

- Baca `references/scene-and-environment.md` buat matematika Transform3D, proyeksi dan picking
  kamera, tabel lampu (termasuk biaya AreaLight3D), semua opsi Environment, field material, cara
  bikin `MeshLibrary`, dan GI baked atau real-time.
- `assets/check_3d_scene.gd` adalah cek headless yang dipakai di langkah 7.

## Related skills

- `game-visuals` bisa bantu milih teknik lighting dan pantulan buat renderer yang aktif.
- `camera-systems`: rasa kamera orbit, follow, dan first-person.
- `godot-physics`: body 3D, CharacterBody3D, area, dan raycast.
- `godot-shaders`: shader spatial.
- `godot-animation`: AnimationTree buat karakter 3D.
- `performance-optimization`: draw call, lampu, LOD, dan budget frame.
- `fps-shooter`: game 3D utuh di atas potongan-potongan ini.

## Version notes

[Migrasi Godot 4.8](https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.8.html)

`Node3D` nggak lagi memanggil `_enter_world` atau `_exit_world`. Tangani
`NOTIFICATION_ENTER_WORLD` dan `NOTIFICATION_EXIT_WORLD` di `_notification`.

Proyek baru 4.8 menyalakan multi-bounce ambient occlusion
(`rendering/lights_and_shadows/multi_bounce_occlusion/enabled`). Ini ngubah tampilan scene Forward+
yang pakai SSAO atau map ambient occlusion, jadi samakan settingnya sebelum membandingkan proyek
hasil upgrade dengan proyek baru.

Terakhir diverifikasi: 2026-12-16 di Godot 4.8-stable: `assets/check_3d_scene.gd` lolos test
headless repo, snippet GDScript-nya sudah dicek kompilasi di binary headless 4.8, dengan error cuma
untuk nama yang disediakan proyek kamu, catatan di bawah cocok dengan class reference dan source
renderer 4.8, dan command `xvfb-run ... --write-movie` di langkah 7 berhasil menulis frame PNG.

- `AreaLight3D` dan editor MeshLibrary khusus baru di 4.7.
- Tonemapper AgX ada sejak 4.4.
- Ambient tanpa environment: Forward+/Mobile jatuh ke default clear color
  (`render_scene_data_rd.cpp`); Compatibility nggak punya fallback (`rasterizer_scene_gles3.cpp`).
- Sumber: [Godot releases](https://github.com/godotengine/godot/releases),
  [Godot 4.7 release page](https://godotengine.org/releases/4.7),
  [Environment and post-processing](https://docs.godotengine.org/en/stable/tutorials/3d/environment_and_post_processing.html),
  [render_scene_data_rd.cpp @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/servers/rendering/renderer_rd/storage_rd/render_scene_data_rd.cpp),
  [rasterizer_scene_gles3.cpp @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/drivers/gles3/rasterizer_scene_gles3.cpp).
