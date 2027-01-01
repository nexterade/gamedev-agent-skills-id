# Referensi material, cahaya & IBL three.js (r155+)

Tabel rujukan dan detail di balik skill materials & lighting.

Contents:

- Contekan material dan intuisi PBR
- Tipe cahaya, intensitas awal, shadow camera per tipe cahaya
- Transparansi & sorting
- IBL tanpa file HDR: PMREM + RoomEnvironment, tone mapping, `OutputPass`

## Contekan material

| Material | Lit? | Dipakai untuk | Parameter utama |
|----------|:----:|---------------|-----------------|
| `MeshBasicMaterial` | nggak | UI, warna datar, billboard, debug | `color`, `map`, `wireframe` |
| `MeshStandardMaterial` | ya (PBR) | kebanyakan permukaan realistis | `roughness`, `metalness`, `map`, `normalMap`, `roughnessMap`, `metalnessMap`, `aoMap`, `emissive` |
| `MeshPhysicalMaterial` | ya (PBR+) | cat mobil, kaca, coating | menambah `clearcoat`, `transmission`, `ior`, `sheen` |
| `MeshPhongMaterial` | ya (legacy) | tampilan mengilap murah, tutorial lama | `shininess`, `specular` |
| `MeshLambertMaterial` | ya (legacy) | matte murah | `color`, `map` |
| `MeshNormalMaterial` | nggak | debug orientasi (nggak butuh cahaya) | — |
| `MeshDepthMaterial` | nggak | debug depth / depth custom | — |
| `MeshToonMaterial` | ya | tampilan cel-shaded | `gradientMap` |

Default ke `MeshStandardMaterial`. Ia merespons cahaya **dan** `scene.environment`, cocok dengan model PBR
glTF, dan pilihan aman untuk aset impor.

### Intuisi PBR yang umum

- `metalness`: 0 untuk non-metal (plastik, kayu, kulit), 1 untuk metal polos. Hindari nilai di antaranya
  kecuali untuk transisi (karat, aus).
- `roughness`: 0 = refleksi cermin tajam, 1 = sepenuhnya diffuse. Kebanyakan permukaan nyata ada di
  0.3–0.8.
- Metal mengambil warnanya dari albedo (`color`/`map`); dielektrik memantulkan environment dengan warna
  mendekati putih.

## Tipe cahaya

| Cahaya | Arah/bentuk | Bikin bayangan | Catatan |
|--------|-------------|:--------------:|---------|
| `AmbientLight(color, intensity)` | seragam, di mana-mana | nggak | fill datar; tanpa bentuk; memantul di material PBR sejak r188 |
| `HemisphereLight(sky, ground, intensity)` | gradien langit ke tanah | nggak | fill outdoor murah yang bagus; memantul di material PBR sejak r188 |
| `DirectionalLight(color, intensity)` | sinar paralel (matahari) | ya (orthographic) | key/shadow light yang biasa |
| `PointLight(color, intensity, distance, decay)` | ke segala arah dari satu titik | ya (biaya 6×) | bohlam, obor |
| `SpotLight(color, intensity, distance, angle, penumbra, decay)` | kerucut | ya (perspective) | senter, panggung |
| `RectAreaLight(color, intensity, w, h)` | persegi lembut | nggak | softbox, layar (butuh helper init) |

Sejak r155, pencahayaan yang physically correct jadi default; saklar lama (`physicallyCorrectLights`,
belakangan `useLegacyLights`) udah nggak ada di rilis sekarang, jadi intensitas tutorial lama kelihatan
terlalu gelap. Intensitas awal yang praktis: key `DirectionalLight` 2–3, fill
`HemisphereLight`/`AmbientLight` ≈ 0.5–1.5, atau nol sampai 0.5 kalau berdampingan dengan environment map,
karena sejak r188 fill menambah refleksinya sendiri. `PointLight`/`SpotLight` pakai `decay` inverse-square
(default 2), jadi cepat meredup — naikkan intensitas atau turunkan `decay` kalau lampu terasa terlalu
redup.

### Shadow camera per tipe cahaya

- `DirectionalLight` → `OrthographicCamera`; kamu set `left/right/top/bottom/near/far`. Paskan dengan
  rapat; frustum kegedean membuang resolusi shadow map.
- `SpotLight` → `PerspectiveCamera`; `fov` mengikuti `angle` spot, aspect otomatis.
- `PointLight` → 6 render (sisi cube); cuma `near`/`far` yang berpengaruh, dan ini bayangan paling mahal.

Setelan: `light.shadow.mapSize` (default 512×512; naikkan ke 1024/2048 untuk tepi lebih tajam dengan biaya
memori), `light.shadow.bias` (negatif kecil buat benerin acne), `light.shadow.normalBias`, dan
`renderer.shadowMap.type` (`BasicShadowMap`, `PCFShadowMap`, `VSMShadowMap`). `PCFShadowMap` udah soft
sejak r182, dan `PCFSoftShadowMap` sekarang cuma fallback ke situ dengan warning di console.
Visualisasikan frustum dengan `new THREE.CameraHelper(light.shadow.camera)`.

## Transparansi & sorting

- Set `material.transparent = true` dan `material.opacity` untuk transparansi blended; three.js mengurutkan
  objek transparan dari belakang ke depan, yang masih bisa salah urut pada geometry yang berpotongan.
- Untuk cutout biner (dedaunan, pagar kawat), pilih `material.alphaTest = 0.5` dengan
  `transparent = false` — ia menulis depth dan menghindari artefak sorting.
- `material.side` = `FrontSide` (default), `BackSide` (interior/skybox), atau `DoubleSide` (plane, daun).
- `depthWrite = false` pada efek additive/transparan yang bertumpuk (partikel) supaya nggak saling
  menutupi.

## IBL tanpa file HDR: PMREM + RoomEnvironment

Kalau nggak punya `.hdr`, bikin environment studio netral secara prosedural:

```js
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';

const pmrem = new THREE.PMREMGenerator(renderer);
const room = new RoomEnvironment();
scene.environment = pmrem.fromScene(room, 0.04).texture;
room.dispose();   // the room's own geometry/materials are no longer needed
pmrem.dispose();  // the generated texture stays valid
```

`RoomEnvironment` diubah posisinya di r183, jadi proyek yang upgrade melewati rilis itu pencahayaannya
agak beda; cek ulang exposure dan `scene.environmentIntensity`. r187 membangun ulang PMREM di cube render
target dan menghapus `CubeUVReflectionMapping`, jadi IBL juga sedikit bergeser saat upgrade melewati r187.
r188 menggeser metal kasar sedikit lagi. Kode di atas nggak berubah.

`PMREMGenerator` melakukan pre-filter environment apa pun (HDR, RoomEnvironment, atau scene yang
dirender) ke format mip-mapped yang di-sample material PBR untuk refleksi di berbagai roughness. Memasang
hasilnya ke `scene.environment` menerangi semua `MeshStandardMaterial`/`MeshPhysicalMaterial` tanpa
menambah cahaya eksplisit (dengan `WebGLRenderer`, `MeshLambertMaterial` dan `MeshPhongMaterial` juga
ikut memakainya sejak r183).

Pasangkan IBL dengan tone mapping untuk hasil filmic: set `renderer.toneMapping` ke
`THREE.ACESFilmicToneMapping`, `THREE.AgXToneMapping`, atau `THREE.NeutralToneMapping` (kurva Khronos 3D
Commerce, dimaksudkan menjaga warna produk tetap dekat dengan nilai aslinya) dan sesuaikan
`renderer.toneMappingExposure`. Default-nya `NoToneMapping`.

Renderer menerapkan `toneMapping` dan konversi output sRGB cuma saat menggambar langsung ke canvas. Dengan
post-processing `EffectComposer`, tambahkan `OutputPass` (dari `three/addons/postprocessing/OutputPass.js`)
di akhir rantai (pass yang butuh input sRGB, seperti FXAA, ditaruh setelahnya), kalau nggak gambarnya
keluar terlalu gelap dan tanpa tone mapping.

Skalakan semua IBL sekaligus dengan `scene.environmentIntensity` (r163+); `material.envMapIntensity` cuma
men-scale `envMap` milik material itu sendiri.
