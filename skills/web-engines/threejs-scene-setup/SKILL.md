---
name: threejs-scene-setup
description: >
  Sets up and debugs a plain three.js r188 game or 3D scene: import maps, Scene, PerspectiveCamera
  and WebGLRenderer, setAnimationLoop with Timer, resize, OrbitControls and WebGPURenderer. Use on
  "Failed to resolve module specifier three", a black canvas or nothing animating. Not for GLB
  loading (`threejs-gltf-loading`), materials (`threejs-materials-lighting`) or React Three Fiber.
---

# three.js scene setup

Bangun dasar yang dibutuhkan setiap game three.js: loading module, scene, kamera dan renderer, satu
render loop, penanganan resize, dan jatah resolusi. Pattern menargetkan **r188**. Baca dulu versi
`three` yang terpasang; addon, default, dan deprecation berubah tiap rilis.

## Kapan dipakai

- Nge-bootstrap scene three.js, benerin canvas hitam atau kosong, bikin canvas responsif, nyiapin loop,
  nambah `OrbitControls`, atau milih antara `WebGLRenderer` dan `WebGPURenderer`.
- `package.json` bergantung pada `three`, atau kodenya `import * as THREE from 'three'`.
- Bukan buat model dan animasi (`threejs-gltf-loading`), tampilan permukaan, cahaya, dan bayangan
  (`threejs-materials-lighting`), atau komponen React Three Fiber (`@react-three/fiber`), yang
  `<Canvas>`-nya memegang renderer dan loop. Untuk 2D, pakai `pixijs-rendering` atau Phaser.

## Alur kerja

1. **Baca `three` dari `package.json` atau import map.** Proyek yang udah ada tetap di rilisnya kecuali
   user minta upgrade. Kalau upgrade, baca Migration Guide dan cek peer range setiap package yang
   dibangun di atas three (lihat [Version notes](#version-notes)).
2. **Resolve `three` dan `three/addons/`** pakai bundler atau import map; addon ada di bawah
   `three/addons/...`.
3. **Buat scene, kamera, dan renderer**, dengan kamera dimundurkan dari origin dan pixel ratio dibatasi
   (Pattern 2).
4. **Buktikan pipeline dengan mesh unlit dulu** (`MeshNormalMaterial`). Baru setelah itu pindah ke
   material lit dan tambah cahaya.
5. **Gerakkan semuanya dari `renderer.setAnimationLoop`** dengan `Timer` dan delta yang di-clamp. Simpan
   state game di objek biasa dan salin ke mesh tiap frame. Mesh jadi tetap sekadar tampilan, dan state
   bisa disimpan serta dites tanpa GPU.
6. **Tangani resize** (aspect, projection matrix, ukuran renderer) dan tambahkan `OrbitControls` selama
   development.
7. **Verifikasi** dengan [Verify](#verify).

## Patterns

### 1. Import map (tanpa bundler)

```html
<canvas id="c"></canvas>
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.188.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.188.0/examples/jsm/"
  }
}
</script>
<script type="module" src="./main.js"></script>
```

Dengan Vite atau webpack, `npm i three` dan import yang sama ter-resolve tanpa map. Untuk self-host,
salin seluruh folder `build/`: `three.module.js` mengimpor `three.core.js`, dan sejak r188
`three.webgpu.js` serta `three.tsl.js` mengimpor `three.nodes.js`.

### 2. Scene, kamera, dan renderer

```js
import * as THREE from 'three';

const canvas = document.querySelector('#c');
const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5)); // starting budget; profile on target hardware
renderer.setSize(window.innerWidth, window.innerHeight);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x101018);

const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 100);
camera.position.set(3, 2, 5);
camera.lookAt(0, 0, 0);

const cube = new THREE.Mesh(new THREE.BoxGeometry(1, 1, 1), new THREE.MeshNormalMaterial());
scene.add(cube);

Object.assign(window, { renderer, scene }); // for the smoke check and console debugging
```

### 3. Render loop dengan Timer

```js
const timer = new THREE.Timer();        // replaces the deprecated THREE.Clock (r183+)
timer.connect(document);                // optional: no huge delta after a hidden tab

renderer.setAnimationLoop(() => {
  timer.update();                      // use performance.now(), like visibility reset
  const dt = Math.min(Math.max(timer.getDelta(), 0), 0.1); // seconds; bound stalls and negative deltas
  cube.rotation.x += dt;                // frame-rate independent
  cube.rotation.y += dt * 0.7;
  renderer.render(scene, camera);
});
// renderer.setAnimationLoop(null); // stop the loop
// timer.dispose();                 // remove visibility listener when tearing down
```

Panggil `update()` tanpa argumen kalau timer-nya di-connect. Reset visibility mengambil sampel
`performance.now()`, jadi mengoper timestamp milik loop bisa menghasilkan delta negatif tepat setelah
tab yang tersembunyi kembali. Clamp juga melindungi accumulator fixed-step; batas atas 0.1 s sengaja
membuang waktu setelah stall, jadi setel sesuai kebijakan catch-up game.

### 4. Resize

```js
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();      // required after changing aspect
  renderer.setSize(window.innerWidth, window.innerHeight);
});
```

### 5. OrbitControls

```js
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
// In the loop, before render: controls.update(); (required every frame with damping)
```

### 6. WebGPURenderer, cuma kalau perlu

Default-nya tetap di `WebGLRenderer`. Pindah kalau proyek butuh node material TSL atau compute shader;
`WebGPURenderer` fallback ke backend WebGL 2 kalau WebGPU nggak ada.

```js
// Official WebGPU examples map both "three" and "three/webgpu" to
// build/three.webgpu.js, plus "three/tsl" to build/three.tsl.js.
import * as THREE from 'three/webgpu';

const renderer = new THREE.WebGPURenderer({ antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5)); // starting budget; profile on target hardware
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);
await renderer.init();                  // required before direct render()/compute()

renderer.setAnimationLoop(() => renderer.render(scene, camera));
```

Scene, kamera, kebanyakan addon, dan `Mesh*Material` bawaan tetap bisa dipakai, kecuali
`MeshDepthMaterial` dan `MeshDistanceMaterial`. GLSL custom (`ShaderMaterial`, `RawShaderMaterial`,
`onBeforeCompile`) dan pass `EffectComposer` nggak bisa: port ke TSL dan `RenderPipeline`
(`PostProcessing` sebelum r183), atau tetap di `WebGLRenderer`.

## Verify

1. `npm run build` (atau `npx tsc --noEmit` dengan `@types/three` yang cocok dengan versi `three`)
   lolos.
2. Dengan `WebGLRenderer` di Pattern 2, jalankan `node smoke.mjs <url>` terhadap dev server setelah
   `npm i -D playwright` dan `npx playwright install chromium`. Pakai session sekali pakai untuk
   context loss. Tanpa browser driver, jalankan cek build dan logika yang tersedia, lalu sebutkan
   langkah rendering yang belum diverifikasi.

```js
import { chromium } from 'playwright';

const browser = await chromium.launch({ channel: process.env.PLAYTEST_CHANNEL });
const errors = [];
try {
  const page = await browser.newPage();
  page.on('pageerror', e => errors.push(e.message));
  page.on('console', m => { if (m.type() === 'error') errors.push(m.text()); });
  await page.goto(process.argv[2]);
  async function checkFrame(path) {
    await page.waitForFunction(() => {
      const r = window.renderer;
      return r?.info.render.calls > 0 && r.domElement.width && r.domElement.height;
    }, null, { timeout: 15000 });
    const first = await page.evaluate(() => window.renderer.info.render.frame);
    await page.waitForFunction(frame => {
      const stats = window.renderer.info.render;
      return stats.frame > frame && stats.calls > 0;
    }, first, { timeout: 5000 });
    await page.screenshot({ path });
  }
  await checkFrame('smoke.png');
  await page.evaluate(async () => {
    const r = window.renderer;
    const ext = r.getContext().getExtension('WEBGL_lose_context');
    if (!ext) throw new Error('Cannot test restore on this backend');
    function once(name) {
      return new Promise((resolve, reject) => {
        const timer = setTimeout(() => reject(new Error('Missing ' + name)), 5000);
        r.domElement.addEventListener(name, () => {
          clearTimeout(timer);
          resolve();
        }, { once: true });
      });
    }
    const lost = once('webglcontextlost');
    ext.loseContext();
    await lost;
    const restored = once('webglcontextrestored');
    // Leave the loss handler before asking the browser to restore.
    setTimeout(() => ext.restoreContext(), 0);
    await restored;
  });
  await checkFrame('smoke-restored.png');
  console.log(JSON.stringify({ errors }, null, 2));
  if (errors.length) process.exitCode = 1;
} catch (error) {
  console.error(errors); // include the original page error even on a wait timeout
  throw error;
} finally {
  await browser.close();
}
```

Periksa kedua screenshot. Yang kedua harus tetap menampilkan scene. Frame counter yang maju dan draw
call bukan nol nggak membuktikan tekstur dan efek selamat. Tes ini mengharapkan animasi WebGL yang
kontinu. Untuk scene render-on-demand, minta satu frame secara eksplisit setelah restore. WebGPU butuh
cek device-loss tersendiri.

## Gotchas

- **`Failed to resolve module specifier "three"`** → nggak ada import map atau bundler. Map-kan
  `"three"` dan `"three/addons/"`; entry addons harus diakhiri `/`.
- **Canvas hitam, tanpa error** → kamera ada di dalam atau di belakang objek, atau material lit nggak
  dapat cahaya. Mundurkan kamera dan tes dengan `MeshNormalMaterial`.
- **Tampilan melar setelah resize** → renderer di-resize tapi `camera.aspect` dan
  `updateProjectionMatrix()` nggak di-update.
- **Lambat atau panas di HiDPI dan HP** → pixel ratio 2 menggambar empat kali pixel dari 1, jadi batas
  2 nggak berefek apa pun di layar 2×. Mulai di 1.25 sampai 1.5 dan sediakan setting resolusi; resolusi
  adaptif ada di reference.
- **Simulasi membeku setelah tab kembali** → di r186 sampai r188, timestamp loop yang dioper ke
  `timer.update(time)` bisa mendahului reset visibility dan menghasilkan delta negatif. Panggil
  `update()` tanpa argumen dan clamp seperti di Pattern 3.
- **`THREE.Clock: This module has been deprecated`** → sejak r183; pakai `THREE.Timer`.
- **Tutorial lama pakai `<script src="three.min.js">` atau `examples/js/...`** → `examples/js` dihapus
  di r148 dan `build/three.min.js` di r161. Pakai module dan import map.
- **OrbitControls terasa mati** → kalau `enableDamping` menyala, `controls.update()` harus jalan tiap
  frame.
- **Canvas jadi hitam setelah GPU reset atau banyak tab** → context WebGL hilang. `WebGLRenderer`
  menangani `webglcontextlost` dan membangun ulang state-nya sendiri saat restore; kode yang memegang
  objek GL mentah atau melewati loop selama context hilang nggak akan pulih. Tes dengan extension
  `WEBGL_lose_context` seperti di Verify.
- **`.render() called before the backend is initialized`** (WebGPURenderer) → `await
  renderer.init()` sebelum `render()`/`compute()` langsung, atau render cuma dari `setAnimationLoop`,
  yang melakukan inisialisasi dulu.
- **`Material "ShaderMaterial" is not compatible`, atau `onBeforeCompile` diabaikan**
  (WebGPURenderer) → ia cuma merender node material. Port efeknya ke TSL atau tetap di
  `WebGLRenderer`.

## References

- Baca [`references/scene-graph.md`](references/scene-graph.md) untuk konvensi koordinat, parenting
  dengan `Group`, `OrthographicCamera` untuk 2.5D, dispose geometry, material, dan tekstur antar level,
  menghentikan loop, render-on-demand, dan resolusi adaptif.

## Related skills

- `web-game-playtest`: coba kontrol dan periksa screenshot dari build lokal.
- `threejs-materials-lighting`: cahaya, bayangan, PBR, dan environment map.
- `threejs-gltf-loading`: memuat model dan memutar animasinya.
- `camera-systems`: desain kamera follow, orbit, dan first-person.
- `fps-shooter`: genre 3D yang dibangun di atas skill ini.

## Version notes

Terakhir diverifikasi: 2026-12-27 terhadap three r188 (npm `three@0.188.0`, terbit 2026-12-21;
`@types/three@0.188.0`). WebGPU dijalankan di software adapter dan di fallback WebGL 2-nya, bukan di
GPU asli.

- `Timer.update()` nggak berubah dari r186 ke r188, jadi catatan delta negatif masih berlaku.
- Package yang dicek dengan r188 pada 2026-12-27: `@react-three/fiber` 9.8.2 dengan
  `@react-three/drei` 10.7.9 bisa di-install dan scene kecil ter-render. `postprocessing` 6.39.6, yang
  dibutuhkan `@react-three/postprocessing` 3.2.2, mensyaratkan three di bawah 0.188, jadi npm menolak
  install; tahan proyek seperti itu di r187 sampai r188 diizinkan.
- r188 menghapus beberapa addon (daftarnya ada di `threejs-materials-lighting`) dan mengubah tampilan
  cahaya ambient dan hemisphere.
- Contoh WebGPU r188 masih me-map `three` dan `three/webgpu` ke `build/three.webgpu.js`.
- Sumber: [r188 release notes](https://github.com/mrdoob/three.js/releases/tag/r188),
  [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide),
  [r188 Timer.js](https://github.com/mrdoob/three.js/blob/r188/src/core/Timer.js),
  [r188 responsive rendering manual](https://github.com/mrdoob/three.js/blob/r188/manual/pages/responsive.html),
  [WebGLRenderer.js context handling](https://github.com/mrdoob/three.js/blob/r188/src/renderers/WebGLRenderer.js).
