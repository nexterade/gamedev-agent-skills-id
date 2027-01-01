---
name: threejs-materials-lighting
description: >
  Lights and shades three.js r188 scenes: standard, physical and unlit materials, lights, shadows,
  HDR environment lighting and tone mapping. Use when a mesh renders black or washed out, shadows
  are missing or full of acne, or EffectComposer darkens the image. Not for renderer setup
  (`threejs-scene-setup`), model loading (`threejs-gltf-loading`) or custom shaders
  (`shader-programming`).
---

# three.js materials and lighting

Bikin permukaan three.js kebaca dengan benar: material yang tepat, rig cahaya, bayangan yang jalan, dan
image-based lighting (IBL). Pattern menargetkan **r188**. Pencahayaan udah physically based sejak r155,
jadi intensitas dari tutorial lama kelihatan jauh terlalu gelap.

## Kapan dipakai

- Mesh ter-render hitam atau datar, perlu milih material, mau nambah cahaya atau bayangan, atau lagi
  nyiapin refleksi environment (IBL).
- Kodenya membuat `MeshStandardMaterial`, `DirectionalLight`, dan sejenisnya, atau nge-set
  `renderer.shadowMap.enabled`, `scene.environment`, atau `renderer.toneMapping`.
- Bukan buat renderer, kamera, dan loop (`threejs-scene-setup`), loading model
  (`threejs-gltf-loading`), atau GLSL custom dan node shader (`shader-programming` buat tekniknya).

## Alur kerja

1. **Singkirkan dulu kemungkinan geometry.** Tukar material ke `MeshNormalMaterial`. Kalau mesh tetap
   hilang, masalahnya di kamera, skala, atau loading, bukan pencahayaan.
2. **Default ke `MeshStandardMaterial`.** Ia bereaksi ke cahaya dan `scene.environment`, dan cocok
   dengan model PBR glTF. Pakai `MeshPhysicalMaterial` cuma untuk clearcoat, transmission, atau sheen,
   dan `MeshBasicMaterial` untuk UI unlit, sprite, dan warna datar.
3. **Terangi scene**: environment map atau fill hemisphere, plus satu key light directional. Mulai key
   di sekitar 2 sampai 3. Kalau pakai environment map, tiadakan fill atau jaga tetap rendah: sejak r188
   keduanya memantul di material standard dan physical.
4. **Nyalakan bayangan di tiga tempat**: renderer, cahaya, dan `castShadow` / `receiveShadow` tiap mesh.
   Lalu paskan shadow camera milik cahaya ke area main.
5. **Tandai tekstur warna sebagai sRGB** dan biarkan map data (normal, roughness, metalness) linear.
6. **Pilih kurva tone mapping** sekali, dan akhiri rantai post-processing apa pun dengan `OutputPass`.
7. **Verifikasi** dengan [Verify](#verify).

## Patterns

### 1. Material PBR dengan key dan fill

```js
import * as THREE from 'three';

const material = new THREE.MeshStandardMaterial({
  color: 0xcc4444,
  roughness: 0.5, // 0 = mirror, 1 = matte
  metalness: 0.0, // 0 = plastic, wood, skin; 1 = bare metal
});
scene.add(new THREE.Mesh(new THREE.SphereGeometry(1, 32, 16), material));

scene.add(new THREE.HemisphereLight(0xbbddff, 0x443322, 1.0)); // sky, ground, intensity
const key = new THREE.DirectionalLight(0xffffff, 2.5);
key.position.set(5, 10, 7);
scene.add(key);
```

### 2. Material unlit dengan tekstur warna

```js
const tex = new THREE.TextureLoader().load('assets/logo.png');
tex.colorSpace = THREE.SRGBColorSpace; // colour maps are sRGB
const logo = new THREE.MeshBasicMaterial({ map: tex, transparent: true }); // ignores lights
```

### 3. Bayangan dengan shadow camera yang pas

```js
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFShadowMap;      // soft since r182

const sun = new THREE.DirectionalLight(0xffffff, 3);
sun.position.set(8, 12, 6);
sun.castShadow = true;
sun.shadow.mapSize.set(2048, 2048);                // default 512
const cam = sun.shadow.camera;                     // orthographic for a DirectionalLight
cam.near = 1; cam.far = 40;
cam.left = -15; cam.right = 15; cam.top = 15; cam.bottom = -15;
scene.add(sun);
// scene.add(new THREE.CameraHelper(cam));         // draw the frustum while tuning

mesh.castShadow = true;
ground.receiveShadow = true;
```

Untuk level yang lebih besar dari shadow frustum, pindahkan cahaya dan `target`-nya mengikuti player
tiap frame, jangan membesarkan frustum, karena itu menyebar map yang sama ke area yang lebih luas.
Tambahkan target ke scene (`scene.add(sun.target)`) supaya world matrix-nya ter-update.

### 4. Set tekstur PBR

```js
const loader = new THREE.TextureLoader();
const colorMap = loader.load('assets/brick_color.jpg');
colorMap.colorSpace = THREE.SRGBColorSpace;
const brick = new THREE.MeshStandardMaterial({
  map: colorMap,
  normalMap: loader.load('assets/brick_normal.jpg'),   // data maps stay linear
  roughnessMap: loader.load('assets/brick_rough.jpg'),
  metalness: 0,
});
```

### 5. Image-based lighting dari file HDR

```js
import { HDRLoader } from 'three/addons/loaders/HDRLoader.js'; // RGBELoader before r180

new HDRLoader().load('assets/studio.hdr', (hdr) => {
  hdr.mapping = THREE.EquirectangularReflectionMapping;
  scene.environment = hdr; // lights and reflects every PBR material
  scene.background = hdr;  // optional backdrop
});
renderer.toneMapping = THREE.ACESFilmicToneMapping; // default is NoToneMapping
renderer.toneMappingExposure = 1.0;
```

Nggak punya file HDR? Reference menunjukkan `RoomEnvironment` lewat `PMREMGenerator`.

## Verify

1. `npm run build` (atau `npx tsc --noEmit`) lolos.
2. Probe **build tes** yang lagi jalan. Sediakan `renderer` dan `scene` ke entry point tes sementara
   (`Object.assign(window, { renderer, scene })`). Setelah scene dimuat, jalankan ekspresi di bawah
   lewat `page.evaluate` milik Playwright. Periksa nilai yang dikembalikan bareng frame yang ter-render.
   Jangan bawa global tes ke build rilis.

```js
(() => {
  const lights = [], casters = [], srgbMissing = [];
  window.scene.traverse((o) => {
    if (o.isLight) lights.push(`${o.type}:${o.intensity}${o.castShadow ? ':shadow' : ''}`);
    if (o.isMesh && o.castShadow) casters.push(o.name || o.type);
    for (const m of [].concat(o.material ?? [])) {
      if (m.map && m.map.colorSpace !== 'srgb') srgbMissing.push(m.name || m.type);
    }
  });
  return {
    lights,
    environment: !!window.scene.environment,
    shadowMap: window.renderer.shadowMap.enabled,
    shadowCasters: casters.length,
    toneMapping: window.renderer.toneMapping, // 0 = NoToneMapping
    colorMapsNotSRGB: srgbMissing,
  };
})();
```

   Harapannya minimal ada satu cahaya atau environment, `shadowMap: true` dengan cahaya `:shadow` dan
   minimal satu caster kalau bayangan diinginkan, serta `colorMapsNotSRGB` kosong. Lalu ambil
   screenshot dan cek highlight menghadap key light dan bayangan jatuh di bawah objek.

## Gotchas

- **Mesh hitam pekat** → material lit tanpa cahaya dan tanpa `scene.environment`. Tambahkan salah satu;
  pastikan geometry-nya dengan `MeshNormalMaterial`. Sebelum r188, metal penuh juga tetap hitam kalau
  cuma ada `AmbientLight` atau `HemisphereLight`; butuh environment map.
- **Metal, permukaan gelap yang basah atau glossy jadi lebih terang atau keabu-abuan setelah upgrade ke
  r188** → cahaya ambient dan hemisphere sekarang memantul di material standard dan physical. Turunkan
  `intensity` cahaya itu. Metal yang halus menampilkan hemisphere sebagai garis tegas langit/tanah;
  kasih environment map saja.
- **`aoMap` terlihat lebih lemah setelah upgrade ke r188** → occlusion sekarang membiarkan cahaya
  memantul, jadi permukaan pucat dan metal terang nggak segelap dulu. Gelapkan atau bake ulang map-nya;
  jaga `aoMapIntensity` di 1 atau kurang.
- **`SSAOPass`, `SAOPass`, `GTAOPass`, `SSRPass`, `TAARenderPass`, `Refractor`, atau `Water2` nggak bisa
  di-import lagi** → r188 menghapusnya dari addons. Tetap di r187, atau pindah ke `WebGPURenderer`, yang
  punya `GTAONode`, `SSAONode`, dan `SSRNode`. `SSAARenderPass` menggantikan `TAARenderPass`.
  `UnrealBloomPass`, `OutputPass`, `Reflector`, dan `Water` masih ada.
- **Terlalu gelap padahal ada cahaya** → intensitas dari tutorial pra-r155. Naikkan key light ke sekitar
  2 sampai 3 atau tambah environment map.
- **Nggak ada bayangan** → salah satu dari tiga saklar kurang: `renderer.shadowMap.enabled`,
  `light.castShadow`, atau `castShadow` / `receiveShadow` pada mesh.
- **Bayangan terpotong atau kotak-kotak** → shadow camera orthographic milik directional light nggak
  mencakup scene, atau mencakup jauh kebanyakan. Paskan `left/right/top/bottom/near/far`, naikkan
  `shadow.mapSize`, dan lihat dengan `CameraHelper`.
- **Shadow acne atau bayangan melayang** → setel `shadow.bias` (negatif kecil) dan `shadow.normalBias`.
- **Warna pudar atau terlalu terang** → tekstur warna yang kamu muat sendiri butuh
  `colorSpace = THREE.SRGBColorSpace`; map data tetap linear. `GLTFLoader` udah menandai tekstur glTF.
- **Gelap dan tanpa tone mapping begitu post-processing ditambah** → tone mapping dan konversi sRGB cuma
  jalan saat render langsung ke canvas. Akhiri rantai `EffectComposer` dengan `OutputPass`.
- **Cahaya environment terlalu kuat atau lemah** → skalakan dengan `scene.environmentIntensity`;
  `material.envMapIntensity` cuma memengaruhi `envMap` milik material itu sendiri.
- **`PCFSoftShadowMap` nge-log warning** → sejak r182 `PCFShadowMap` udah soft dan `PCFSoftShadowMap`
  fallback ke situ.
- **Bayangan point light menjatuhkan frame rate** → tiap cahaya merender scene enam kali. Pertahankan
  satu directional light yang membuat bayangan dan palsukan sisanya.

## References

- Baca [`references/materials-lights-table.md`](references/materials-lights-table.md) saat milih
  material, mencari parameter dan satuan cahaya, benerin sorting transparansi atau cutout `alphaTest`,
  bikin IBL dari `RoomEnvironment` tanpa file HDR, atau milih kurva tone mapping dengan
  post-processing.

## Related skills

- `game-visuals` bisa bantu mengenali highlight, refleksi, atau bayangan mana yang dimau player.
- `threejs-scene-setup`: renderer, kamera, dan loop.
- Untuk model impor yang hitam, pakai `threejs-gltf-loading` buat memeriksa material mesh di
  `gltf.scene`. Coba cahaya dan environment yang udah pasti benar sebelum mengganti tekstur asli.
- `shader-programming`: efek shader custom sebagai teknik.

## Version notes

Terakhir diverifikasi: 2026-12-27 terhadap three r188 (npm `three@0.188.0`, terbit 2026-12-21).
Pattern dijalankan di r187 dan r188 berdampingan di headless Chromium.

- r155 menjadikan physically based lighting sebagai default; r163 menambah
  `scene.environmentIntensity`; r180 men-deprecate `RGBELoader` demi `HDRLoader`; r182 membuat
  `PCFShadowMap` soft; r183 mengubah posisi `RoomEnvironment`; r187 membangun ulang PMREM di cube render
  target dan menghapus `CubeUVReflectionMapping`, jadi IBL terlihat agak beda setelah upgrade.
- r188 membuat cahaya ambient dan hemisphere memantul
  ([#35580](https://github.com/mrdoob/three.js/pull/35580)), melembutkan ambient occlusion
  ([#35586](https://github.com/mrdoob/three.js/pull/35586)), dan membuat `LightProbe` berhenti
  menerangi apa pun (pakai `scene.environment`). Material Lambert dan Phong, directional light, dan
  bayangan ter-render seperti di r187.
- `mapSize` bayangan masih default 512 di r188.
- Sumber: [r188 release notes](https://github.com/mrdoob/three.js/releases/tag/r188),
  [Migration Guide 187→188](https://github.com/mrdoob/three.js/wiki/Migration-Guide#187--188),
  [r188 source](https://github.com/mrdoob/three.js/tree/r188/src).
