# Referensi Godot Shading Language (Godot 4.x)

Pendamping mendalam buat `godot-shaders`. Bahasanya mirip GLSL dengan built-in dari engine.

Contents: tipe shader dan fungsi processor · built-in umum · hint uniform · render mode · varying ·
displacement vertex() · light() custom · normal map 2D · visual shader · catatan performa

## Tipe shader dan fungsi processor

| `shader_type` | Dipakai oleh | Fungsi utama | Output utama |
|---------------|---------|----------------|-------------------|
| `canvas_item` | Material `CanvasItem` 2D | `vertex`, `fragment`, `light` | `COLOR` |
| `spatial` | Material `Mesh`/surface 3D | `vertex`, `fragment`, `light` | `ALBEDO`, `EMISSION`, `ALPHA`, `ROUGHNESS`, `METALLIC`, `NORMAL_MAP` |
| `particles` | Proses `GPUParticles` | `start`, `process` | `VELOCITY`, `TRANSFORM`, `COLOR` |
| `sky` | Material `Sky` | `sky` | `COLOR` |
| `fog` | `FogVolume` | `fog` | `DENSITY`, `ALBEDO`, `EMISSION` |
| `texture_blit` | `DrawableTexture2D` (4.7+) | `blit` | `COLOR0`–`COLOR3` |

## Built-in umum

canvas_item: `UV`, `COLOR`, `TEXTURE`, `TEXTURE_PIXEL_SIZE`, `SCREEN_UV`,
`SCREEN_PIXEL_SIZE`, `VERTEX`, `TIME`, `POINT_COORD`, dan di `vertex()` `MODEL_MATRIX`,
`CANVAS_MATRIX`, `SCREEN_MATRIX` (`MODELVIEW_MATRIX` versi 3.x udah nggak ada).

spatial: `VERTEX` (model/lokal), `NORMAL`, `TANGENT`, `UV`, `UV2`, `VIEW`, `ALBEDO`,
`ALPHA`, `EMISSION`, `ROUGHNESS`, `METALLIC`, `SPECULAR`, `NORMAL_MAP`, `TIME`,
`CAMERA_POSITION_WORLD`, `MODEL_MATRIX`, `VIEW_MATRIX`, `PROJECTION_MATRIX`, `FRAGCOORD`.

## Hint uniform (4.x)

```glsl
uniform float speed : hint_range(0.0, 1.0) = 0.5;
uniform float gain  : hint_range(0.0, 2.0, 0.01);     // min, max, step
uniform vec4 col    : source_color = vec4(1.0);       // sRGB color picker
uniform sampler2D tex : source_color, filter_linear_mipmap, repeat_enable;
uniform sampler2D screen_tex : hint_screen_texture, filter_linear_mipmap;
uniform sampler2D depth_tex  : hint_depth_texture;
uniform sampler2D normal_rough : hint_normal_roughness_texture;
group_uniforms Movement;                               // Inspector grouping
uniform float amplitude = 1.0;
```

Qualifier filter/repeat sampler: `filter_nearest`, `filter_linear`,
`filter_nearest_mipmap`, `filter_linear_mipmap`, `repeat_enable`, `repeat_disable`.

Set dari kode: `material.set_shader_parameter("name", value)`;
baca dengan `get_shader_parameter("name")`.

## Render mode

Modifier di baris pertama setelah tipe, dipisah koma:

- spatial: `unshaded`, `cull_disabled`, `cull_front`, `depth_draw_opaque`,
  `depth_test_disabled`, `blend_add`, `blend_mul`, `diffuse_toon`, `specular_toon`,
  `world_vertex_coords`, `vertex_lighting`, `shadows_disabled`, `ambient_light_disabled`.
- canvas_item: `blend_mix` (default), `blend_add`, `blend_sub`, `blend_mul`,
  `blend_premul_alpha`, `unshaded`, `light_only`.

```glsl
shader_type spatial;
render_mode unshaded, cull_disabled;
```

## varying (oper data vertex -> fragment)

```glsl
varying vec3 world_pos;
void vertex()   { world_pos = (MODEL_MATRIX * vec4(VERTEX, 1.0)).xyz; }
void fragment() { ALBEDO = fract(world_pos); }
```

## Displacement vertex()

```glsl
void vertex() {
    VERTEX.y += sin(VERTEX.x * 4.0 + TIME * 2.0) * 0.1;   // wave the mesh
}
```

## light() custom (contoh toon ramp, spatial)

```glsl
void light() {
    float ndl = dot(NORMAL, LIGHT);
    float ramp = step(0.0, ndl);                 // hard two-tone
    // LIGHT_COLOR already includes energy * PI, and Godot multiplies
    // DIFFUSE_LIGHT by ALBEDO after light(), so leave ALBEDO out here.
    DIFFUSE_LIGHT += LIGHT_COLOR / PI * ramp * ATTENUATION;
}
```

Buat `AreaLight3D` (baru di 4.7), bercabang di `LIGHT_IS_AREA` dan tambahkan
`LIGHT_AREA_DIFFUSE_MULTIPLIER * ATTENUATION * LIGHT_COLOR` sebagai gantinya, seperti contoh resmi.

## Normal map 2D

Buat 2D yang kena cahaya, tulis `NORMAL_MAP` di fragment `canvas_item` (atau assign normal map di
node) dan tambahkan `Light2D`/`PointLight2D` ke scene; `light()` mengatur responsnya.

## Visual shader

`VisualShader` bikin kamu bisa menyusun graph yang sama node per node dan mengekspornya ke bahasa
ini. Berguna buat iterasi; kode hasilnya Godot Shading Language standar. Konversi ke teks
`.gdshader` kalau butuh kontrol presisi atau mau di-version di source.

## Catatan performa

- Texture fetch dan `discard` itu operasi umum yang paling mahal; minimalkan dua-duanya.
- Bercabang di uniform (konstan per draw) murah; bercabang di nilai per pixel bisa lambat.
- Hitung di `vertex()` dan oper lewat `varying` kalau nilainya linear di satu segitiga.
- Utamakan `mix()`, `step()`, `smoothstep()`, `clamp()` ketimbang `if` buat pemilihan per pixel.
