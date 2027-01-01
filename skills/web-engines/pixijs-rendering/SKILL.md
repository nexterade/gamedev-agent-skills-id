---
name: pixijs-rendering
description: >
  Builds and debugs 2D browser game rendering with PixiJS v8: async init, Assets loading, the
  Container and Sprite scene graph, pointer dragging and v7-to-v8 migration. Use when a game or
  playable ad uses pixi.js, or on a blank canvas, clicks not firing, or drag stopping at the
  sprite edge. Not for dashboards or charts, Phaser (`phaser-core`) or 3D (`threejs-scene-setup`).
---

# PixiJS 8 rendering untuk game

Siapin dan susun renderer game PixiJS **8.23**: `Application` yang async, loading aset lewat `Assets`,
scene graph `Container`, loop ticker, event pointer, dan render group. PixiJS cuma menggambar; nggak
ada scene, fisika, atau input mapping. Game yang butuh itu semua bawaan biasanya lebih cocok pakai
Phaser. Dengan PixiJS, loop, screen manager, dan kode collision kamu tulis sendiri.

## Kapan dipakai

- Mulai game atau playable PixiJS v8, benerin canvas kosong, nyusun display list, muat tekstur dan
  sprite sheet, animasi pakai ticker, atau nanganin input pointer.
- `package.json` bergantung pada `pixi.js` 8.x dan kodenya import dari `'pixi.js'`.
- Bukan buat dashboard, chart, atau UI non-game lain, proyek Phaser (`phaser-core`), atau 3D
  (`threejs-scene-setup`). Kode PixiJS v7 (`new Application({...})`, `Loader`, `beginFill`) harus
  dimigrasi dulu; daftar ganti namanya ada di Gotchas.

## Alur kerja

1. **Baca versi yang terpasang.** v8 mengubah boot, loading, Graphics, dan event, jadi jawaban v7 dari
   ingatan bakal rusak di sini.
2. **Buat, lalu `await app.init({...})`.** Constructor v8 nggak menerima opsi. Append `app.canvas` ke
   halaman.
3. **Muat dulu sebelum membangun.** `await Assets.load(...)` atau bundle manifest per layar; `Texture`
   yang dikembalikan itulah yang diterima `Sprite`.
4. **Bangun display list dari `Container`**, satu per layer (world, efek, HUD). Transform child relatif
   ke parent; child yang ditambah belakangan digambar di atas.
5. **Jalankan logika game di satu callback ticker** yang diskalakan dengan `ticker.deltaMS / 1000`
   (detik) atau `ticker.deltaTime` (≈1 per frame 60 Hz). Simpan aturan di modul biasa yang dipanggil
   callback itu.
6. **Nyalakan input per objek** dengan `eventMode = 'static'`, lalu `on('pointerdown', ...)`.
7. **Beres-beres saat ganti layar**: `destroy()` yang kamu buang dan `Assets.unload()` yang nggak
   dibutuhkan layar berikutnya.
8. **Verifikasi** dengan [Verify](#verify).

## Patterns

### 1. Boot async

```js
import { Application, Assets, Sprite } from 'pixi.js';

const app = new Application();
await app.init({
  background: '#1099bb',
  resizeTo: window,
  antialias: true,
  // preference: 'webgpu', // a hint; default order is webgl, webgpu, canvas
});
document.body.appendChild(app.canvas);
Object.assign(window, { app }); // for the smoke check and console debugging (TS-safe)

const texture = await Assets.load('assets/bunny.png');
const bunny = new Sprite(texture);
bunny.anchor.set(0.5);
bunny.position.set(app.screen.width / 2, app.screen.height / 2);
app.stage.addChild(bunny);
```

### 2. Layer sebagai container

```js
import { Container } from 'pixi.js';

const world = new Container();       // camera: move or scale this, not every sprite
const hud = new Container();         // added last, so it draws over the world
app.stage.addChild(world, hud);

world.position.set(-camera.x, -camera.y);
world.scale.set(2);
```

### 3. Satu game loop di ticker

```js
app.ticker.add((ticker) => {
  const dt = ticker.deltaMS / 1000;  // seconds since the last frame
  stepGame(state, input, dt);        // rules live in a plain module
  bunny.rotation += 1.5 * dt;
});
```

### 4. Input pointer dan dragging

Pakai satu pointer per drag. Posisi sprite itu lokal terhadap parent-nya. Konversi dulu dari koordinat
layar supaya titik pegang tetap di bawah jari di dalam world yang di-scale.

```js
bunny.eventMode = 'static';
bunny.cursor = 'grab';
let drag = null;
bunny.on('pointerdown', event => {
  if (drag || event.button !== 0) return;
  const p = event.getLocalPosition(bunny.parent);
  drag = { id: event.pointerId, dx: p.x - bunny.x, dy: p.y - bunny.y };
});
bunny.on('globalpointermove', event => {
  if (drag?.id !== event.pointerId) return;
  const p = event.getLocalPosition(bunny.parent);
  bunny.position.set(p.x - drag.dx, p.y - drag.dy);
});
function release(event) {
  if (drag?.id === event.pointerId) drag = null;
}
function cancel() { drag = null; }
bunny.on('pointerup', release).on('pointerupoutside', release);
app.canvas.addEventListener('pointercancel', release);
window.addEventListener('blur', cancel);

// Call as part of this sprite's teardown.
function removeDrag() {
  cancel();
  app.canvas.removeEventListener('pointercancel', release);
  window.removeEventListener('blur', cancel);
  bunny.destroy(); // removes its own listeners, leaves shared textures alone
}
```

Coba pegang di luar titik tengah. Drag melewati batas lama sprite, lepas di luar, lalu gerak lagi.
Coba batalkan sebuah sentuhan dan mulai drag baru. Jari kedua harusnya nggak berpengaruh ke drag
pertama.

### 5. Muat aset per layar berdasarkan nama

```js
// addBundle works at any time; Assets.init({ manifest }) only works before the first load.
Assets.addBundle('level-1', [
  { alias: 'hero', src: 'assets/hero.png' },
  { alias: 'atlas', src: 'assets/characters.json' }, // TexturePacker JSON
]);
Assets.addBundle('level-2', [{ alias: 'boss', src: 'assets/boss.png' }]);

const level = await Assets.loadBundle('level-1');
const hero = new Sprite(level.hero);
Assets.backgroundLoadBundle('level-2'); // warm the next screen while this one plays
```

### 6. Render group untuk layer statis besar

```js
const background = new Container({ isRenderGroup: true });
app.stage.addChildAt(background, 0);
// Hundreds of static tiles go in here. Moving `background` stays cheap;
// adding and removing children every frame cancels the benefit.
```

## Verify

1. `npm run build` (atau `npx tsc --noEmit`) lolos.
2. Dengan dev server jalan dan `window.app` diekspos seperti di Pattern 1, jalankan
   `node smoke.mjs <url>` setelah `npm i -D playwright` dan `npx playwright install chromium`.
   Contoh ini mengharapkan ticker yang jalan. Untuk rendering on-demand, tunggu draw pertama versimu
   sendiri. Tanpa browser driver, jalankan cek build dan logika yang tersedia, lalu sebutkan cek
   visual atau input mana yang masih tersisa.

```js
import { chromium } from 'playwright';

const browser = await chromium.launch({ channel: process.env.PLAYTEST_CHANNEL });
const errors = [];
try {
  const page = await browser.newPage();
  page.on('pageerror', e => errors.push(e.message));
  page.on('console', m => { if (m.type() === 'error') errors.push(m.text()); });
  page.on('requestfailed', r => errors.push(r.failure()?.errorText));
  await page.goto(process.argv[2]);
  await page.waitForFunction(() => {
    const app = window.app;
    return app?.renderer && app.stage.children.length > 0 && app.ticker.started &&
      app.canvas.width > 0 && app.canvas.height > 0;
  }, null, { timeout: 15000 });
  const first = await page.evaluate(() => window.app.ticker.lastTime);
  await page.waitForFunction(t => window.app.ticker.lastTime > t, first, { timeout: 5000 });
  await page.screenshot({ path: 'smoke.png' });
  const state = await page.evaluate(() => ({
    backend: window.app.renderer.name,
    stageChildren: window.app.stage.children.length,
    tickerRunning: window.app.ticker.started,
    canvasSize: [window.app.canvas.width, window.app.canvas.height],
  }));
  console.log(JSON.stringify({ ...state, errors }, null, 2));
  if (errors.length) process.exitCode = 1;
} catch (error) {
  console.error(errors); // include the original page error even on a wait timeout
  throw error;
} finally {
  await browser.close();
}
```

Harapannya: ada nama backend, jumlah child bukan nol, `tickerRunning: true`, ukuran canvas selain
0 × 0, dan tanpa error. Buka `smoke.png`: display list yang benar tapi teksturnya hilang tetap merender
sprite kosong.

## Gotchas

- **Canvas kosong, atau `TypeError` saat baca `canvas` atau `screen`** → `init()` nggak di-await, atau
  opsinya dioper ke constructor. `app.stage` langsung ada, tapi `app.renderer` masih `undefined`
  sampai `init()` selesai.
- **Callback ticker nggak menganimasikan apa pun (`NaN`)** → argumen callback itu `Ticker`, bukan angka
  delta. Baca `ticker.deltaTime` atau `ticker.deltaMS` darinya.
- **Kecepatan berubah mengikuti frame rate** → gerakan nggak diskalakan dengan delta. `deltaTime` itu
  pengali (≈1 di 60 Hz), bukan milidetik.
- **Klik nggak ngapa-ngapain** → `eventMode` masih `'passive'`. Pakai `'static'`, atau `'dynamic'` buat
  objek yang bergerak di bawah kursor yang diam.
- **Drag berhenti di tepi objek** → `pointermove` di v8 cuma menyala di atas objek; pakai
  `globalpointermove`.
- **Warning `AssetManager already initialized`, lalu `loadBundle` mengembalikan `undefined`** →
  `Assets.init({ manifest })` jalan setelah sebuah `Assets.load`, jadi manifest diabaikan. Panggil
  `init` sekali sebelum load apa pun, atau daftarkan bundle dengan `Assets.addBundle`.
- **`Texture.from(url)` menghasilkan tekstur kosong** → di v8 ia cuma membaca cache `Assets`.
  `await Assets.load(url)` dulu, lalu pakai tekstur yang dikembalikan.
- **`addChild` pada `Sprite`, `Graphics`, atau `Text` nge-log warning deprecation** → di v8 cuma
  `Container` yang boleh punya child. Taruh sprite dan child-nya berdampingan di dalam `Container`.
- **Klik kanan membuka menu browser di atas game** → dengarkan `contextmenu` di objeknya dan panggil
  `event.preventDefault()` (PixiJS 8.22+); membatalkan `rightdown` nggak menghentikan menu. Di 8.x
  yang lebih lama, pasang listener `contextmenu` native ke `app.canvas`.
- **Pixel art buram atau berkedip halus** → set `TextureStyle.defaultOptions.scaleMode =
  'nearest'` sebelum loading (atau `texture.source.scaleMode = 'nearest'` per tekstur), dan oper
  `roundPixels: true` ke `init()`.
- **Kode khusus WebGPU gagal di sebagian mesin** → `preference` cuma petunjuk dan PixiJS bisa fallback.
  Cabangkan berdasarkan `app.renderer.name` sebelum pakai fitur khusus backend.
- **Memori naik terus antar level** → `removeChild` nggak membebaskan apa pun di GPU. `destroy()` objek
  yang dibuang dan `Assets.unload()` aset yang nggak dipakai layar berikutnya.
- **Kedip atau tekstur rusak setelah app dibuat ulang di tab yang sama** → destroy yang lama dengan
  `app.destroy({ removeView: true, releaseGlobalResources: true })`.
- **Porting kode v7** → `Loader`/`loader.add` jadi `Assets.load`;
  `new Application({...})` jadi constructor kosong plus `await app.init({...})`;
  `beginFill()`/`endFill()` jadi `.rect(...).fill(...)` yang bentuknya dulu; `app.view` jadi
  `app.canvas`; `interactive = true` jadi `eventMode = 'static'`; `buttonMode` jadi
  `cursor = 'pointer'`; `cacheAsBitmap` jadi `cacheAsTexture()`. `app.view` lama dan opsi constructor
  masih jalan dengan warning deprecation; `interactive = true` masih alias diam-diam untuk
  `eventMode = 'static'`, tapi lebih baik pakai `eventMode`.

## References

- Baca [`references/assets-and-display.md`](references/assets-and-display.md) saat ngurus sprite sheet
  dan animasi, loading dan unloading di background, `Graphics`, `Text` dan `BitmapText`,
  `TilingSprite`, `ParticleContainer`, filter, atau pembongkaran dan context loss.

## Related skills

- `web-game-playtest`: tangkap input, perubahan state, dan error runtime di build lokal.
- `phaser-core`: framework game 2D lengkap dengan scene, fisika, dan input.
- `create-game-assets`: bikin dan pack sprite serta atlas yang dimuat PixiJS.
- `game-ui-ux`: aturan layout HUD dan menu untuk layer `hud`.
- `prototype-fast`: greyboxing slice yang bisa dimainin.

## Version notes

Terakhir diverifikasi: 2026-12-14 terhadap pixi.js 8.23.0 (npm `latest`, rilis 2026-11-11).

- 8.22 menambah event federated `contextmenu`.
- 8.23 mengirim `globalpointermove`, `globalmousemove`, dan `globaltouchmove` ke ancestor interaktif
  dari objek di bawah pointer (misalnya `app.stage` yang interaktif) sekali per gerakan, bukan dua
  kali; kode yang menghitung jumlah panggilan atau menjumlah pergerakan per panggilan bakal melihat
  setengahnya.
- Urutan renderer `["webgl", "webgpu", "canvas"]`, warning deprecation untuk opsi constructor,
  `app.view`, dan `addChild` pada leaf, serta `Texture.from` yang cuma baca cache, dicek di build
  8.23.0.
- Quick Start PixiJS masih bilang Vite 6.0.6 ke bawah gagal pada top-level `await` di kode boot; di
  versi itu bungkus boot dalam fungsi async. Vite saat ini 8.x.
- Sumber: [v8.23.0 release notes](https://github.com/pixijs/pixijs/releases/tag/v8.23.0),
  [v8.22.0 release notes](https://github.com/pixijs/pixijs/releases/tag/v8.22.0),
  [PixiJS v8 migration guide](https://pixijs.com/8.x/guides/migrations/v8),
  [Quick Start](https://pixijs.com/8.x/guides/getting-started/quick-start),
  `npm view pixi.js dist-tags`.
