# Scene graph, kamera & cleanup three.js (r150+)

Pendalaman di balik skill scene-setup: konvensi koordinat, hierarki `Object3D`, kamera orthographic,
disposal resource, dan jatah resolusi.

Contents:

- Koordinat & konvensi
- Hierarki Object3D
- PerspectiveCamera vs OrthographicCamera
- Dispose resource (menghindari leak)
- Menghentikan dan memulai ulang loop
- Render-on-demand
- Resolusi adaptif

## Koordinat & konvensi

- Sistem koordinat right-handed: **+X kanan, +Y atas, +Z ke arah penonton**. `PerspectiveCamera` yang baru
  dibuat menghadap **-Z**.
- Rotasi dalam **radian** (kecuali `fov` milik `PerspectiveCamera`, yang dalam derajat). Pakai
  `THREE.MathUtils.degToRad(deg)` kalau kamu berpikir dalam derajat.
- Satuannya bebas tapi harus konsisten. Model glTF dibuat dalam meter; pilih satu skala dan pakai terus di
  seluruh proyek.

## Hierarki Object3D

Semua benda visual (`Mesh`, `Group`, `Camera`, `Light`) meng-extend `Object3D` dan punya `position`,
`rotation`, `quaternion`, dan `scale`. Child mewarisi transform parent-nya.

```js
import * as THREE from 'three';

const turret = new THREE.Group();         // empty transform node
turret.add(barrelMesh);                   // child, positioned relative to turret
scene.add(turret);
turret.rotation.y = Math.PI / 4;          // rotates the whole group

barrelMesh.removeFromParent();            // detach (r129+)
scene.add(barrelMesh);                    // re-parent to the scene root
```

Helper traversal/pencarian yang berguna:

```js
scene.getObjectByName('Player');          // first descendant with that .name
root.traverse((obj) => { /* visit every descendant */ });
obj.getWorldPosition(new THREE.Vector3()); // world-space position
```

Hindari men-scale parent dari objek fisika/gameplay: scale parent yang bukan satu terus terbawa ke child
dan bikin matematika world-space (raycast, jarak) rawan salah.

## PerspectiveCamera vs OrthographicCamera

- **PerspectiveCamera(fov, aspect, near, far)** — objek mengecil seiring jarak. Default untuk 3D. Jaga
  `near`/`far` serapat yang scene izinkan; rasio far/near yang raksasa merusak presisi depth (z-fighting).
- **OrthographicCamera(left, right, top, bottom, near, far)** — tanpa perspektif; ideal untuk 2.5D,
  isometrik, atau tampilan ala CAD. Sesuaikan ukuran frustum dengan aspect:

```js
const aspect = window.innerWidth / window.innerHeight;
const d = 5;
const cam = new THREE.OrthographicCamera(-d * aspect, d * aspect, d, -d, 0.1, 100);
// On resize, recompute left/right from the new aspect, then updateProjectionMatrix().
```

Setelah mengubah property proyeksi apa pun (`aspect`, `fov`, extent frustum, `zoom`), panggil
`camera.updateProjectionMatrix()`.

## Dispose resource (menghindari leak)

three.js nggak bisa garbage-collect memori GPU buat kamu. Menghapus objek dari scene nggak membebaskan
apa pun di GPU; geometry, material, dan tekstur harus kamu dispose secara eksplisit.

```js
// Disposes everything under obj. Skip geometries/materials/textures that other
// objects still share, or they will be re-uploaded (or break) on the next frame.
function disposeObject(obj) {
  obj.traverse((node) => {
    if (node.geometry) node.geometry.dispose();
    const materials = Array.isArray(node.material) ? node.material : [node.material];
    for (const mat of materials) {
      if (!mat) continue;
      for (const key of Object.keys(mat)) {
        const value = mat[key];
        if (value && value.isTexture) value.dispose(); // map, normalMap, etc.
      }
      mat.dispose();
    }
    if (node.isSkinnedMesh) node.skeleton.dispose();    // bone texture
    node.dispose();   // Object3D.dispose() (r186+): shadow maps, instancing buffers
  });
  obj.removeFromParent();
}
```

`Object3D.dispose()` ada di setiap objek sejak r186 (sebelumnya cuma cahaya, `InstancedMesh`, dan
`BatchedMesh` yang punya — jaga dengan `node.dispose?.()` di rilis lama). Method dasarnya nggak
membebaskan geometry, material, atau tekstur; itu tetap manual (`BatchedMesh` pengecualian: ia memiliki
dan men-dispose geometry-nya sendiri).

Dispose juga render target (`renderTarget.dispose()`) dan, saat pembongkaran total, renderer
(`renderer.dispose()`). Saat ganti level, dispose subtree level lama sebelum memuat yang berikutnya, atau
memori naik di tiap transisi.

## Menghentikan dan memulai ulang loop

`renderer.setAnimationLoop(fn)` memulai loop; `setAnimationLoop(null)` menghentikannya (misalnya saat tab
tersembunyi lewat Page Visibility API, atau menu terbuka). Ini juga loop yang diwajibkan WebXR —
`requestAnimationFrame` nggak menggerakkan frame XR.

## Render-on-demand

Untuk scene statis atau editor, kamu nggak butuh loop kontinu. Render cuma saat ada yang berubah (input,
event `change` milik controls, step tween):

```js
let needsRender = true;
controls.addEventListener('change', () => { needsRender = true; });
renderer.setAnimationLoop(() => {
  controls.update();          // keeps damping alive; fires 'change' while moving
  if (!needsRender) return;
  needsRender = false;
  renderer.render(scene, camera);
});
```

Ini memangkas pemakaian GPU/baterai drastis untuk konten tanpa animasi.

## Resolusi adaptif

Pixel ratio itu jatah fill rate: rasio 2 menggambar empat kali pixel dari 1 pada ukuran CSS yang sama.
Menurunkannya membantu kalau GPU yang jadi bottleneck, bukan kalau simulasinya.

Untuk mengadaptasinya saat runtime:

- Ukur frame time selama beberapa detik setelah aset termuat dan shader warm up. Abaikan interval tab
  tersembunyi dan stall loading.
- Kalau tekanan GPU yang berkelanjutan melebihi jatah, turunkan rasio per 0.25 sampai batas bawah yang
  dipilih (misalnya 1). Jangan pernah di atas device ratio atau setting user.
- Tunggu cooldown dan pakai threshold pemulihan terpisah yang lebih tinggi sebelum menaikkannya lagi, atau
  rasionya bakal bolak-balik.
- Terapkan ulang rasio yang dipilih saat display atau `devicePixelRatio` berubah, dan resize render target
  serta buffer post-processing supaya cocok dengan renderer.
