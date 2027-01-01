---
name: godot-shaders
description: >
  Godot 4 Shading Language syntax and pipeline: canvas_item, spatial and particle shaders,
  built-ins, ShaderMaterial wiring, a headless compile check and 3.x porting. Use for a .gdshader,
  a SHADER ERROR, shader parameters set from GDScript, or an effect that looks washed out or sorts
  wrong. Not for effect maths such as dissolve or outline (`shader-programming`).
---

# Godot Shaders (4.x)

Tulis file `.gdshader` dalam Godot Shading Language, sambungkan ke material, dan buktikan bisa
dikompilasi. Targetnya **Godot 4.8** (lihat Version notes). Teknik efeknya (matematika dissolve,
outline, toon ramp) ada di `shader-programming`; skill ini mencakup sintaks, built-in, dan pipeline
Godot.

## Kapan dipakai

- Menulis atau porting kode `.gdshader`, benerin `SHADER ERROR`, menyambungkan `ShaderMaterial`,
  milih render mode, atau set uniform dari kode.

**Kapan *nggak* dipakai:** teknik shading lintas engine → `shader-programming`;
`StandardMaterial3D`, lampu, dan environment → `godot-3d-essentials`. Properti node `GPUParticles`
(beda dengan shader `particles`) di luar cakupan skill ini.

## Alur kerja

1. **Pilih tipe shader** di baris pertama: `shader_type canvas_item;` buat apa pun yang `CanvasItem`
   (Sprite2D, TextureRect, Control) atau `shader_type spatial;` buat mesh 3D. `particles`, `sky`,
   `fog`, dan `texture_blit` (4.7+, buat `DrawableTexture2D`) juga ada.
2. **Tulis output yang diharapkan tipe itu:** `COLOR` di `canvas_item`; `ALBEDO`, `EMISSION`,
   `ROUGHNESS`, `METALLIC` di `spatial`. `vertex()` menggerakkan geometri; `light()` mengganti
   lighting.
3. **Ekspos nilai yang bisa di-tune sebagai `uniform`** dengan hint (`source_color` buat warna,
   `hint_range` buat slider) biar muncul di Inspector dan di-color-manage.
4. **Sambungkan materialnya.** Di `.tscn` ini teks biasa, jadi nggak perlu klik-klik Inspector:

   ```ini
   [ext_resource type="Shader" path="res://fx/scroll.gdshader" id="1_fx"]

   [sub_resource type="ShaderMaterial" id="ShaderMaterial_fx"]
   shader = ExtResource("1_fx")
   shader_parameter/scroll_speed = 0.5

   [node name="Water" type="Sprite2D" parent="."]
   material = SubResource("ShaderMaterial_fx")
   ```

   Dari kode: `material.set_shader_parameter("scroll_speed", 0.5)`.
5. **Cek sebelum selesai.**
   - Kompilasi semua shader secara headless pakai Pattern 4, lalu grep log-nya:

     ```bash
     godot --headless --path . --script res://tests/compile_shaders.gd > shaders.log 2>&1
     grep -nE "SHADER ERROR|Shader compilation failed" shaders.log   # no output = pass
     ```

     Headless pakai renderer dummy yang tetap menjalankan compiler shader Godot, jadi sintaks,
     built-in nggak dikenal, variabel output salah, dan hint jelek semuanya kelihatan. Driver GPU
     nggak dijalankan. Kalau bisa, jalankan renderer proyek (Forward+, Mobile, atau Compatibility),
     bandingkan frame di lighting yang sama, dan periksa log renderer. Tandai cek visual yang masih
     butuh hardware.
   - Kalau kamu menyambungkan material di `.tscn`, jalankan juga
     `scripts/check_godot_project.py <project-dir>` dari skill `godot-nodes-scenes` buat memastikan
     path `ext_resource`.
   - Kalau engine nggak tersedia, verifikasi referensi resource dan sebutkan material yang belum
     dikompilasi. Sertakan command di atas biar bisa direproduksi.

## Patterns

### 1. canvas_item: tint dan UV yang scroll

```glsl
shader_type canvas_item;

uniform vec4 tint : source_color = vec4(1.0);
uniform float scroll_speed : hint_range(0.0, 2.0) = 0.3;

void fragment() {
    vec2 uv = UV + vec2(TIME * scroll_speed, 0.0);
    COLOR = texture(TEXTURE, uv) * tint;          // TEXTURE = the node's own texture
}
```

Texture node harus repeat biar scroll-nya nyambung: set `texture_repeat` di CanvasItem, atau sample
`uniform sampler2D tex : repeat_enable;` milik sendiri.

### 2. spatial: rim emissive di material opaque

```glsl
shader_type spatial;

uniform vec4 base_color : source_color = vec4(0.2, 0.5, 1.0, 1.0);
uniform vec3 rim_color : source_color = vec3(0.6, 0.8, 1.0);
uniform float rim_power : hint_range(0.5, 8.0) = 3.0;

void fragment() {
    ALBEDO = base_color.rgb;
    float rim = pow(1.0 - clamp(dot(NORMAL, VIEW), 0.0, 1.0), rim_power);  // view space
    EMISSION = rim_color * rim;                   // no ALPHA write: stays opaque
}
```

### 3. Efek post yang baca layar (hint 4.x, bukan SCREEN_TEXTURE)

```glsl
shader_type canvas_item;

uniform sampler2D screen_tex : hint_screen_texture, filter_linear_mipmap;
uniform float blur : hint_range(0.0, 4.0) = 1.0;

void fragment() {
    vec2 px = SCREEN_PIXEL_SIZE * blur;
    vec4 c = texture(screen_tex, SCREEN_UV);
    c += texture(screen_tex, SCREEN_UV + vec2(px.x, 0.0));
    c += texture(screen_tex, SCREEN_UV - vec2(px.x, 0.0));
    COLOR = c / 3.0;
}
```

### 4. Cek kompilasi headless buat semua `.gdshader`

```gdscript
# res://tests/compile_shaders.gd
extends SceneTree

func _initialize() -> void:
    var paths := _find("res://", "gdshader")
    for path in paths:
        print("compiling ", path)                 # a SHADER ERROR prints right after this
        var shader := load(path) as Shader
        shader.get_shader_uniform_list()         # forces the compile; load() alone is lazy
    print("Compiled %d shaders" % paths.size())
    quit(0)

func _find(dir: String, ext: String) -> PackedStringArray:
    var found := PackedStringArray()
    for file in DirAccess.get_files_at(dir):
        if file.get_extension() == ext:
            found.append(dir.path_join(file))
    for sub in DirAccess.get_directories_at(dir):
        if not sub.begins_with("."):             # skips .godot/ and other hidden folders
            found.append_array(_find(dir.path_join(sub), ext))
    return found
```

Shader yang tertanam di `.tscn` (`[sub_resource type="Shader"]`) bukan file; cakup dengan smoke-run
scene itu (`--scene res://... --quit-after 10`) dan grep dengan cara yang sama.

## Gotchas

- **Ganti nama 3.x → 4.x.** `SCREEN_TEXTURE` dan `DEPTH_TEXTURE` dihapus; deklarasikan
  `uniform sampler2D x : hint_screen_texture;` (atau `hint_depth_texture`) dan sample dengan
  `SCREEN_UV`. Forward+ juga punya `hint_normal_roughness_texture`. `hint_color`/`hint_albedo`
  → `source_color`; `hint_white`/`hint_black` → `hint_default_white`/`hint_default_black`.
  Di `vertex()` milik `canvas_item`, `MODELVIEW_MATRIX` versi 3.x sekarang jadi `MODEL_MATRIX` /
  `CANVAS_MATRIX` / `SCREEN_MATRIX`.
- **Variabel output salah.** Di `fragment()` spatial, `COLOR` itu warna vertex yang read-only, jadi
  assign ke situ error kompilasi; tulis `ALBEDO`.
- **Uniform warna tanpa `source_color`** diperlakukan sebagai nilai linear mentah dan kelihatan
  pudar atau gelap.
- **Objek digambar di urutan salah, nggak ada bayangan, atau ngelewatin SSAO (3D)** → shader spatial
  membaca atau menulis `ALPHA`, yang mindahin seluruh material ke pipeline transparan walaupun
  nilainya selalu `1.0`. Buat potongan tegas, set `ALPHA_SCISSOR_THRESHOLD`, yang tetap di pass
  opaque.
- **Sampling di luar UV [0,1] di-clamp** kecuali uniform sampler-nya punya `repeat_enable` (atau,
  buat `TEXTURE`, `texture_repeat` di node-nya nyala).
- **Efek loncat sekali sejam** → `TIME` wrap di `rendering/limits/time/time_rollover_secs`
  (3600 secara default). Pilih periode yang habis membagi rollover, atau kasih uniform waktu
  sendiri.
- **`load()` doang nggak mengompilasi shader.** `Shader` bikin objek sisi GPU-nya saat pertama
  dipakai, makanya Pattern 4 manggil `get_shader_uniform_list()`.
- **`discard` merusak early depth testing** dan lebih mahal di sebagian GPU; utamakan alpha kalau
  blend mode-nya memungkinkan.

## References

- Baca `references/shading-language.md` kalau butuh built-in per tipe shader, nama render mode,
  qualifier filter/repeat sampler, `varying`, displacement `vertex()`, fungsi `light()` custom,
  normal map 2D, atau aturan performa.

## Related skills

- `shader-programming` buat teknik efek (dissolve, outline, fresnel, vignette).
- `godot-3d-essentials` buat material, environment, dan tempat shader spatial dipakai.
- `godot-ui-control` buat menerapkan shader ke UI.
- `godot-gdscript-headless-testing` buat menjalankan Pattern 4 di CI.

## Version notes

[Migrasi Godot 4.8](https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.8.html)

Buat compositor effect setelah pass transparan, depth cuma di-resolve kalau `access_resolved_depth`
true. Verifikasi pass dan flag-nya sebelum debugging shader.

Terakhir diverifikasi: 2026-12-16 di binary headless Godot 4.8-stable: semua shader di skill ini dan
referensinya berhasil dikompilasi pakai Pattern 4 (shader kontrol yang sengaja dirusak mencetak
`SHADER ERROR`), dan contoh GDScript-nya bisa dikompilasi.

- Renderer headless (dummy) mengompilasi shader pakai compiler shader engine dan mencetak baris
  `SHADER ERROR:`; resource `Shader` dikompilasi secara lazy saat pertama dipakai.
- Render mode dan built-in yang tercantum di referensi ada di `shader_types.cpp` dan
  `shader_language.cpp` milik 4.8.

Sumber: [dummy material_storage.cpp @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/servers/rendering/dummy/storage/material_storage.cpp),
[shader.cpp @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/scene/resources/shader.cpp),
[shader_types.cpp @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/servers/rendering/shader_types.cpp),
[Shading language](https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/shading_language.html),
[Upgrading from Godot 3 to 4](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html).
