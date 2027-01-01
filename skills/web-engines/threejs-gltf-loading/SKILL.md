---
name: threejs-gltf-loading
description: >
  Loads glTF/GLB models into three.js r188 and plays their animations: GLTFLoader, DRACO, Meshopt
  and KTX2 decoders, AnimationMixer cross-fades and SkeletonUtils clones. Use when a model is
  invisible or tiny, decoder files 404, animations never play, or clones share one skeleton. Not
  for scene setup (`threejs-scene-setup`) or lighting (`threejs-materials-lighting`).
---

# three.js glTF loading

Muat model `.gltf` / `.glb`, termasuk geometry terkompresi (DRACO, Meshopt) dan tekstur (KTX2), lalu
putar animation clip-nya. Pattern menargetkan **r188**; proyek yang udah ada tetap di rilis yang
di-pin kecuali user minta upgrade. glTF adalah format runtime yang dijadikan default: OBJ nggak punya
scene graph atau animasi, dan FBX berat di-parse di browser.

## Kapan dipakai

- Impor model atau karakter, memeriksa hierarki node, memutar atau mem-blend clip, spawn banyak salinan
  musuh beranimasi, atau benerin model yang nggak muncul.
- Filenya `.gltf` / `.glb`, atau kodenya mengimpor `GLTFLoader`, `DRACOLoader`, atau `KTX2Loader` dari
  `three/addons/loaders/...`.
- Bukan buat renderer, kamera, dan loop (`threejs-scene-setup`), pencahayaan dan material model
  (`threejs-materials-lighting`), atau setting modelling dan export di tool DCC.

## Alur kerja

1. **Periksa file sebelum nulis kode loader** kalau `gltf-transform` tersedia:
   `npx @gltf-transform/cli inspect model.glb` menampilkan daftar mesh, extension (misalnya
   `KHR_draco_mesh_compression`, `EXT_meshopt_compression`, `KHR_texture_basisu`), clip, dan ukuran
   tekstur. Tiap extension kompresi yang tercantum butuh decoder-nya dipasang.
2. **Muat dengan `GLTFLoader`** (`loadAsync` di kode async). Hasilnya punya `gltf.scene`, root
   `Object3D`, dan `gltf.animations`, sebuah `AnimationClip[]`.
3. **Tambahkan `gltf.scene` dan bingkai di kamera.** Satuan glTF itu meter; log nama dan bounds buat
   menemukan bagian yang bakal dikontrol kode.
4. **Satu `AnimationMixer` per root beranimasi**, action dari `mixer.clipAction(clip)`, dan
   `mixer.update(seconds)` tiap frame.
5. **Pasang decoder** untuk extension yang ketemu di langkah 1. Sejak r185, `DRACOLoader` dan
   `KTX2Loader` menemukan file decoder bawaannya tanpa path.
6. **Verifikasi** dengan [Verify](#verify).

## Patterns

### 1. Muat dan bingkai model

```js
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const gltf = await new GLTFLoader().loadAsync('assets/robot.glb');
const root = gltf.scene;
scene.add(root);

const box = new THREE.Box3().setFromObject(root);
console.log('size (m):', box.getSize(new THREE.Vector3()).toArray());
console.log('clips:', gltf.animations.map((c) => c.name));
```

### 2. Putar sebuah clip

```js
const timer = new THREE.Timer();            // THREE.Clock is deprecated since r183
const mixer = new THREE.AnimationMixer(gltf.scene);
const run = THREE.AnimationClip.findByName(gltf.animations, 'Run') ?? gltf.animations[0];
mixer.clipAction(run).play();

renderer.setAnimationLoop(() => {
  timer.update();
  mixer.update(timer.getDelta());           // seconds, not milliseconds
  renderer.render(scene, camera);
});
```

### 3. Cross-fade antar clip

```js
const actions = Object.fromEntries(gltf.animations.map((c) => [c.name, mixer.clipAction(c)]));
let current = actions.Idle;
current.play();

function transitionTo(name, duration = 0.3) {
  const next = actions[name];
  if (!next || next === current) return;
  next.reset().play();                      // rewind and clear an old fade
  current.crossFadeTo(next, duration, false);
  current = next;
}
```

### 4. Geometry dan tekstur terkompresi

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { DRACOLoader, DRACO_GLTF_CONFIG } from 'three/addons/loaders/DRACOLoader.js';
import { KTX2Loader } from 'three/addons/loaders/KTX2Loader.js';
import { MeshoptDecoder } from 'three/addons/libs/meshopt_decoder.module.js';

const loader = new GLTFLoader()
  .setDRACOLoader(new DRACOLoader().setDecoderPath(DRACO_GLTF_CONFIG)) // glTF-only WASM build (r185+)
  .setKTX2Loader(new KTX2Loader().detectSupport(renderer))             // needs the renderer
  .setMeshoptDecoder(MeshoptDecoder);
// Share this one loader for every model so decoders and workers are created once.
```

Di rilis sebelum r185, atau kalau host nggak menyajikan file bawaannya, salin
`examples/jsm/libs/draco/` dan `libs/basis/` dari `three` yang terpasang, lalu oper folder itu ke
`setDecoderPath` / `setTranscoderPath`.

### 5. Cari bagian berdasarkan nama

```js
const wheels = [];
gltf.scene.traverse((node) => {
  if (node.name.startsWith('Wheel')) wheels.push(node);
});
// In the loop: for (const w of wheels) w.rotation.x += dt * 4;
```

### 6. Kecilkan model tanpa kehilangan bagian yang dibutuhkan kode

```bash
# Meshopt, WebP textures at most 1024 px; no flattening, named joins or instancing.
npx @gltf-transform/cli optimize in.glb out.glb \
  --compress meshopt --texture-compress webp --texture-size 1024 \
  --flatten false --join-named false --instance false
npx @gltf-transform/cli validate out.glb
```

Secara default, `optimize` meratakan hierarki dan menggabungkan mesh, termasuk yang bernama. Di model
tanpa animasi, ia juga mengganti lima node atau lebih yang pakai mesh yang sama (salinan identik ikut
dihitung, karena deduplikasi dilakukan dulu) dengan satu node GPU-instanced tanpa nama
(`EXT_mesh_gpu_instancing`). Itu memangkas draw call, tapi kode yang mencari `Wheel_FL` atau
menganimasikan node pintu jadi nggak menemukan apa-apa. Pertahankan tiga flag di atas untuk model apa
pun yang diakses kode. Node marker kosong (socket, spawn point) tetap dipangkas kecuali kamu juga oper
`--join false --prune false`, dan quantization meshopt memindahkan mesh milik node bernama yang punya
child ke child baru tanpa nama, jadi cari mesh itu di antara child-nya. Output-nya butuh
`setMeshoptDecoder` (Pattern 4).

## Verify

1. **Cek file**: `npx @gltf-transform/cli validate model.glb` untuk tiap file baru atau berubah;
   benerin error yang dilaporkan sebelum debug kode loader.
2. **Build**: `npm run build` (atau `npx tsc --noEmit`) lolos.
3. **Probe runtime**. Di entry point tes, ekspos `scene` dan `mixer` di `window`
   (`Object.assign(window, { scene, mixer })`). Tunggu aset selesai dimuat, lalu jalankan ekspresi di
   bawah lewat `page.evaluate` milik Playwright. Bandingkan hasilnya dengan capture model yang lagi
   bergerak. Jangan bawa global tes ke production.

```js
(async () => {
  const before = window.mixer?.time ?? null;
  await new Promise((r) => setTimeout(r, 500));
  const meshes = [];
  window.scene.traverse((o) => { if (o.isMesh) meshes.push(o.name || o.type); });
  return { meshes: meshes.length, mixerAdvanced: before !== null && window.mixer.time > before };
})();
```

   Harapannya jumlah mesh bukan nol dan `mixerAdvanced: true`, lalu cek screenshot untuk skala dan
   orientasi.

## Gotchas

- **Model termuat tapi nggak kelihatan apa-apa** → material PBR tanpa cahaya atau environment (lihat
  `threejs-materials-lighting`), atau skalanya meleset 100 kali (export sentimeter). Log bounding box
  dari Pattern 1.
- **`gltf` undefined di luar callback** → `load` itu asynchronous. Pakai `loadAsync`, atau isi
  referensi bersama di dalam callback.
- **Animasi nggak pernah bergerak** → `mixer.update` nggak dipanggil tiap frame, dikasih milidetik, atau
  `play()` nggak pernah dipanggil.
- **404 untuk file `draco_*` atau `basis_*`, atau error decode** → file decoder nggak disajikan, atau
  berasal dari rilis three.js lain. Sajikan salinan dari `three` yang terpasang dan arahkan loader ke
  situ.
- **`No DRACOLoader instance provided`**, **`setKTX2Loader must be called before loading
  KTX2 textures`**, atau **`setMeshoptDecoder must be called before loading compressed files`**
  → file-nya pakai `KHR_draco_mesh_compression`, `KHR_texture_basisu`, atau kompresi meshopt; pasang
  decoder-nya (Pattern 4).
- **`.hasFeature() called before the backend is initialized`** → `KTX2Loader.detectSupport` jalan pada
  `WebGPURenderer` sebelum `await renderer.init()` selesai.
- **Menambahkan model yang sama dua kali malah memindahkannya** → satu `Object3D` cuma punya satu
  parent. Clone, dan pakai `SkeletonUtils.clone` untuk skinned mesh (lihat reference).
- **Clone beranimasi barengan, atau cuma satu yang gerak** → `.clone()` biasa berbagi skeleton; pakai
  `SkeletonUtils.clone` dan mixer terpisah per clone.
- **Bagian bernama hilang setelah `gltf-transform optimize`** → langkah flatten, join, dan instance
  default menggabungkannya. Jalankan ulang dengan
  `--flatten false --join-named false --instance false`.
- **Offset hasil bake melawan kontrol runtime** → exporter bisa nge-bake skala atau rotasi ke node
  child. Dump nama dan transform lokal dulu; re-parent bagian itu di bawah `Object3D` baru supaya
  pivot-nya bersih, atau minta export ulang dengan transform yang udah di-apply.

## References

- Baca [`references/loaders-and-animation.md`](references/loaders-and-animation.md) untuk progress bar
  `LoadingManager` di banyak loader, spawn banyak musuh beranimasi dengan `SkeletonUtils.clone`, detail
  looping dan blending `AnimationAction`, catatan hosting decoder, dan checklist exporter buat dikasih
  ke artist.

## Related skills

- `threejs-scene-setup`: renderer, kamera, dan loop.
- `threejs-materials-lighting`: pencahayaan dan environment supaya model PBR kelihatan benar.
- `create-game-assets`: briefing, sourcing, dan ngecek aset 3D-nya.
- `fps-shooter`: genre 3D yang dibangun di atas skill ini.

## Version notes

Terakhir diverifikasi: 2026-12-27 terhadap three r188 (npm `three@0.188.0`, terbit 2026-12-21).
`@gltf-transform/cli` 4.5.1 dicek 2026-11-30 dan masih rilis terbaru.

- r185: `DRACOLoader` dan `KTX2Loader` default ke folder decoder bawaannya; `DRACO_GLTF_CONFIG`
  ditambah; `DRACOLoader.setDecoderConfig()` deprecated (rencananya dihapus di r194). r183:
  `KHR_meshopt_compression` didukung di samping `EXT_meshopt_compression`. r181:
  `KTX2Loader.detectSupportAsync()` deprecated.
- r188 membawa file decoder DRACO dan Basis yang sama dengan r187 dan nggak butuh perubahan di sini.
  Pattern memuat DRACO, KTX2 dengan Meshopt, dan karakter beranimasi yang di-clone di keduanya.
- Default `optimize` gltf-transform 4.5.1: `--compress meshopt`, `--flatten true`,
  `--join true`, `--join-named true`, `--instance true` (`--instance-min 5`),
  `--simplify true`, `--texture-compress auto`, `--texture-size 2048`.
  `--texture-compress ktx2` butuh command `ktx` dari KTX-Software 4.4.0 atau lebih baru di
  `PATH`.
- Sumber: [r188 release notes](https://github.com/mrdoob/three.js/releases/tag/r188),
  [r188 DRACOLoader.js](https://github.com/mrdoob/three.js/blob/r188/examples/jsm/loaders/DRACOLoader.js),
  [r188 GLTFLoader.js](https://github.com/mrdoob/three.js/blob/r188/examples/jsm/loaders/GLTFLoader.js),
  [glTF Transform CLI](https://gltf-transform.dev/cli), `npx @gltf-transform/cli optimize --help`.
