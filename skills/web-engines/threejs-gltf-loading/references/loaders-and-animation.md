# three.js glTF: detail loader, kompresi & animasi (r188)

Pendalaman di balik skill glTF: menggabungkan decoder, loading async dengan progress, meng-clone skinned
mesh, dan kebersihan exporter. Catatan menandai di mana rilis lama berbeda.

Contents:

- Kompresi: DRACO, Meshopt, KTX2 (hosting file decoder, kecocokan versi)
- Loading async dengan progress bar
- Memakai ulang model berkali-kali (`SkeletonUtils.clone`, `InstancedMesh`)
- Detail AnimationMixer
- Kebersihan exporter (Blender → glTF)

## Kompresi: DRACO, Meshopt, KTX2

Pipeline glTF production sering mengompresi geometry (DRACO atau Meshopt) dan tekstur (KTX2/Basis).
Setup loader-nya ada di Pattern 4 di `SKILL.md`; catatan ini membahas hosting dan kecocokan versi:

- Kalau file default-nya 404 (sebagian setup bundler/host nggak menyajikannya), salin
  `examples/jsm/libs/draco/` dan `examples/jsm/libs/basis/` dari `three` yang terpasang ke aset statis,
  lalu panggil `draco.setDecoderPath('/decoders/draco/')` dan
  `ktx2.setTranscoderPath('/decoders/basis/')`. Folder CDN yang di-pin seperti
  `https://cdn.jsdelivr.net/npm/three@0.188.0/examples/jsm/libs/basis/` juga bisa; di rilis sebelum r185
  salah satu path ini wajib.
- Sajikan file decoder/transcoder dari rilis `three` yang terpasang; salinan dari rilis lama bisa gagal
  saat loading.
- `ktx2.detectSupport(renderer)` butuh renderer udah ada duluan. Dengan `WebGPURenderer`,
  `await renderer.init()` sebelum memanggilnya (`detectSupportAsync()` deprecated sejak r181).
- `DRACOLoader.setDecoderConfig()` deprecated sejak r185; loader memilih sendiri WASM atau JS.
- Kompresi mengecilkan download tapi menambah waktu decode CPU/Worker; ukur dua-duanya.

## Loading async dengan progress bar

```js
import { LoadingManager } from 'three';

const manager = new LoadingManager();
manager.onProgress = (url, loaded, total) => {
  setBarWidth(`${(loaded / total) * 100}%`);
};
manager.onLoad = () => hideLoadingScreen();

const loader = new GLTFLoader(manager);

// Promise form — clean with async/await and Promise.all for many assets.
const [hero, level] = await Promise.all([
  loader.loadAsync('assets/hero.glb'),
  loader.loadAsync('assets/level.glb'),
]);
scene.add(hero.scene, level.scene);
```

`LoadingManager` menggabungkan progress dari semua loader yang memakainya bersama, jadi satu bar bisa
mencakup model, tekstur, dan audio.

## Memakai ulang model berkali-kali

Menambahkan `gltf.scene` yang sama ke scene dua kali nggak menduplikasinya — malah memindahkannya. Untuk
menaruh banyak instance karakter beranimasi, clone dengan `SkeletonUtils` supaya skinned mesh dan
skeleton-nya ter-clone dengan benar (`.clone()` biasa nggak menduplikasi skeleton):

```js
import * as THREE from 'three';
import { clone as skeletonClone } from 'three/addons/utils/SkeletonUtils.js';

const enemy = await loader.loadAsync('assets/enemy.glb');
const mixers = [];
for (let i = 0; i < 10; i++) {
  const instance = skeletonClone(enemy.scene);
  instance.position.x = i * 2;
  scene.add(instance);
  const mixer = new THREE.AnimationMixer(instance);   // each clone needs its own mixer
  mixer.clipAction(enemy.animations[0]).play();       // clips can be shared
  mixers.push(mixer);
}
// In the loop: for (const m of mixers) m.update(dt);
```

Untuk mesh statis (non-skinned), pilih `InstancedMesh` untuk ribuan salinan — digambar dalam satu call.

## Detail AnimationMixer

- Satu `AnimationMixer` per root object beranimasi; buat semua `AnimationAction` dari mixer itu
  (`mixer.clipAction(clip)`).
- `action.play()` memulainya; `action.stop()`/`action.reset()` memutarnya balik ke awal.
- Looping: `action.setLoop(THREE.LoopRepeat)` (default) atau `THREE.LoopOnce` dengan
  `action.clampWhenFinished = true` untuk menahan pose akhir.
- `action.timeScale` mempercepat/memperlambat clip; `action.weight` mem-blend dua clip yang sedang
  diputar (misalnya walk↔run berdasarkan speed).
- Blend transisi dengan `from.crossFadeTo(to, duration, warp)` atau
  `to.crossFadeFrom(from, duration, warp)`.
- Dengarkan penyelesaian: `mixer.addEventListener('finished', (e) => {...})`.

Selalu majukan dengan waktu nyata: panggil `timer.update()` lalu `mixer.update(timer.getDelta())` di
dalam loop (`THREE.Timer`; `Clock` deprecated sejak r183).

## Kebersihan exporter (Blender → glTF)

Kebanyakan masalah "model kelihatan salah" itu masalah authoring, bukan bug loader:

- **Apply transform** sebelum export (Object → Apply → All Transforms) supaya node punya
  position/rotation/scale identity; kalau nggak, offset hasil bake melawan kontrol runtime.
- **Satu root yang bersih.** Usahakan satu root `Object3D` tanpa transform dan dengan nama child yang
  bermakna, supaya bagian bisa di-re-parent ke scene dengan murah.
- **Buat dalam meter**, skala dunia nyata. Hindari men-scale parent.
- **Kasih nama node dan clip** — nanti dicari berdasarkan nama (`getObjectByName`,
  `AnimationClip.findByName`).
- Pilih `.glb` (satu file biner) untuk web; ia membundel geometry, tekstur, dan animasi dalam satu
  request.
