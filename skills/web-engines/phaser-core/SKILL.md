---
name: phaser-core
description: >
  Sets up and debugs Phaser 4 games (and pinned Phaser 3.90): Game config, Scene lifecycle, the
  loader, scene transitions and Phaser 3 to 4 migration. Use when code imports phaser, or on a
  black screen, assets undefined in create, or a HUD scene behind the game. Not for colliders
  (`phaser-arcade-physics`), HUD layout (`game-ui-ux`) or PixiJS (`pixijs-rendering`).
---

# Phaser 4 core

Bangun fondasi game Phaser: satu `Phaser.Game`, satu scene per layar, aset yang dimuat per scene ke
cache global, dan pemisahan yang jelas antara aturan game dan scene yang menggambarnya. Proyek baru
menargetkan **Phaser 4.3**. Pertahankan versi yang udah ke-lock, termasuk 3.90 atau 4.2, kecuali user
minta migrasi.

## Kapan dipakai

- Mulai game Phaser, nyusun scene, muat aset, nyambungin kamera, ngoper data antar scene, atau porting
  kode Phaser 3 ke Phaser 4.
- Proyeknya punya `phaser` di `package.json`, `import Phaser from 'phaser'`, atau class yang
  meng-extend `Phaser.Scene`.
- Bukan buat body, collider, dan gerakan (`phaser-arcade-physics`), fisika Matter.js, atau desain menu
  dan HUD yang netral engine (`game-ui-ux`; muat bareng skill ini untuk kerjaan UI).

## Alur kerja

1. **Baca major version yang terpasang.** Cek `package.json` dan lockfile. Phaser 3 dan 4 berbagi
   model scene tapi beda renderer, jadi snippet v3 bisa jalan tapi tetap kelihatan salah di v4.
2. **Jauhin aturan dari scene.** Taruh state dan aturan (skor, giliran, inventory, AI) di modul biasa
   tanpa import Phaser. Scene baca state itu, gambar, dan kirim balik aksi input. Aturannya jadi bisa
   jalan di `node --test` tanpa browser, dan restart tinggal bikin state baru.
3. **Buat satu game dari config** dengan `type: Phaser.AUTO`, ukuran, mode `scale`, dan array `scene`.
   Scene pertama di array (dan yang punya `active: true`) jalan saat boot.
4. **Satu subclass `Scene` per layar** dengan key unik. Reset state permainan di `init()`, antrekan
   aset di `preload()`, bangun objek di `create()`, jalankan per frame di `update(time, delta)`.
5. **Pindah layar pakai kata kerja yang tepat** (`start`, `launch`, `run`, `switch`, `sleep`; lihat
   Patterns 4) dan bagi data lewat `this.registry` atau `events` milik scene.
6. **Tentuin tempat UI.** Tampilan skor atau health cocok di scene HUD paralel. Menu dan setting yang
   banyak teks lebih enak sebagai HTML di atas canvas (`this.add.dom` atau overlay biasa).
7. **Verifikasi** dengan build dan smoke check headless di [Verify](#verify).

## Patterns

### 1. Config game dan boot

```js
// main.js: one Game owns the renderer, loop, cache and Scene Manager.
import Phaser from 'phaser';
import BootScene from './scenes/BootScene.js';
import PlayScene from './scenes/PlayScene.js';
import HudScene from './scenes/HudScene.js';

const config = {
  type: Phaser.AUTO,               // WebGL, Canvas only as a fallback
  parent: 'game',                  // id of the element that holds the canvas
  width: 800,
  height: 600,
  backgroundColor: '#1d1d28',
  scale: { mode: Phaser.Scale.FIT, autoCenter: Phaser.Scale.CENTER_BOTH },
  dom: { createContainer: true },  // only if you use this.add.dom(); needs `parent`
  scene: [BootScene, PlayScene, HudScene], // later in the list = drawn on top
};

const game = new Phaser.Game(config);
```

### 2. Scene dengan lifecycle lengkap

```js
// scenes/PlayScene.js
import Phaser from 'phaser';
import { createRun, stepRun } from '../rules/run.js'; // plain module, no Phaser import

export default class PlayScene extends Phaser.Scene {
  constructor() {
    super('play');
  }

  init(data = {}) {
    this.run = createRun({ level: data.level ?? 1 }); // runs on every (re)start
    this.registry.set('score', this.run.score); // establish the key before the HUD subscribes
  }

  preload() {
    this.load.image('player', 'assets/player.png');
    this.load.spritesheet('coin', 'assets/coin.png', { frameWidth: 16, frameHeight: 16 });
  }

  create() {
    this.player = this.add.sprite(400, 300, 'player');
    this.cursors = this.input.keyboard.createCursorKeys();
    if (!this.scene.isActive('hud')) this.scene.launch('hud');
  }

  update(time, delta) {
    const dir = (this.cursors.right.isDown ? 1 : 0) - (this.cursors.left.isDown ? 1 : 0);
    stepRun(this.run, { dir }, delta / 1000); // delta is milliseconds
    this.player.x = this.run.playerX;
    // Updating an existing key emits changedata-score even if the value is unchanged.
    if (this.registry.get('score') !== this.run.score) this.registry.set('score', this.run.score);
  }
}
```

### 3. Data dan event lintas scene

```js
// HUD scene: react to registry changes instead of polling every frame.
create() {
  this.scoreText = this.add.text(10, 10, '', { fontSize: '20px', color: '#fff' });
  const onScore = (_parent, value) => this.scoreText.setText(`Score: ${value}`);
  onScore(null, this.registry.get('score') ?? 0); // sync on launch and every HUD restart
  this.registry.events.on('changedata-score', onScore);
  // The registry outlives scenes: remove the listener or it stacks on every restart.
  this.events.once('shutdown', () => this.registry.events.off('changedata-score', onScore));
}

```

Penulisan pertama ke sebuah key memancarkan `setdata`. Cuma penulisan berikutnya yang memancarkan
`changedata-score`. Isi registry di `init` milik Play dan render nilai saat ini waktu HUD dibuka,
sekalipun game memuat skor yang bukan nol. Untuk pesan sementara ke HUD yang lagi jalan, pakai
`this.scene.get('hud').events.emit('show-message', 'Level cleared!')`.

### 4. Transisi scene

```js
this.scene.start('gameover', { score }); // stop this scene, start the target
this.scene.launch('hud');                // run in parallel; restarts it if already running
this.scene.run('hud');                   // wake if asleep, resume if paused, else start
this.scene.switch('menu');               // sleep this scene, start or wake the target
this.scene.pause();                      // stop updating, keep drawing (modal menus)
this.scene.sleep();                      // stop updating and drawing, keep state
this.scene.bringToTop('hud');            // draw order follows the scene list
```

### 5. HTML di atas canvas

```js
// Requires dom.createContainer and parent in the game config (Pattern 1).
const panel = this.add.dom(400, 300).createFromHTML(`
  <form class="settings"><label>Volume <input name="vol" type="range"></label></form>`);
panel.addListener('input');
panel.on('input', (event) => this.sound.setVolume(event.target.value / 100));
```

### 6. Kamera mengikuti

```js
this.cameras.main.setBounds(0, 0, 1600, 1200);
this.cameras.main.startFollow(this.player, true, 0.1, 0.1); // lerp follow
```

## Verify

1. Build atau type-check dulu: `npm run build` (atau `npx tsc --noEmit` di proyek TypeScript) harus
   lolos.
2. Tes modul aturan dengan `node --test` kalau langkah 2 di alur kerja diikuti.
3. Jalankan build asli di browser, lalu cek error halaman, request gagal, dan scene yang aktif. Tunggu
   sampai gameplay siap, lalu **buktikan input memengaruhi permainan**. Untuk tes Playwright yang
   udah ada, entry khusus tes bisa mengekspos `window.game = game`. Pakai nama scene dan kontrol yang
   asli. Contoh ini menganggap player udah dimuat, nggak terhalang, dan punya ruang buat gerak.

```js
// After navigation, inside a test with a Playwright page.
await page.waitForFunction(() => {
  const scenes = window.game?.scene;
  return scenes?.isActive('play') && scenes.isActive('hud') &&
    scenes.getScene('play').player?.active;
}, null, { timeout: 15000 });
const x = await page.evaluate(() => window.game.scene.getScene('play').player.x);
await page.keyboard.down('ArrowRight');
try {
  await page.waitForFunction(start => window.game.scene.getScene('play').player.x > start, x);
} finally {
  await page.keyboard.up('ArrowRight');
}
```

4. Periksa screenshot. Cek skor awal yang bukan nol, dapatkan satu poin, restart dua kali, lalu
   pastikan HUD ke-reset dan update sekali per perubahan. Pakai `web-game-playtest` buat run browser
   yang bisa diulang kalau terpasang. Jangan bawa global khusus tes ke build publik.

## Gotchas

- **Aset `undefined` di `create`** → nggak diantrekan di `preload`, atau key-nya salah. Loader jalan
  di antara `preload` dan `create`. File yang gagal muncul sebagai 404 di console, dan sprite yang
  pakai key itu menggambar tekstur "missing" bawaan Phaser.
- **State bocor setelah restart** → field di-set di constructor. Instance scene dipakai ulang, jadi
  reset state permainan di `init()` dan kosongkan collection saat `shutdown`.
- **HUD hilang, ke-reset, atau tergambar di bawah** → `start` menghentikan scene gameplay; pakai
  `launch`. `launch` atau `run` kedua pada scene yang lagi jalan akan me-restart-nya, jadi jaga dengan
  `isActive`. Scene digambar sesuai urutan daftar scene; panggil `bringToTop('hud')` kalau HUD
  didaftarkan duluan.
- **State scene yang dibaca tepat setelah `start`/`launch` masih basi** → operasi scene diantrekan dan
  baru jalan di awal step game berikutnya.
- **`No DOM Container set in game config`** dari `this.add.dom()` → tambahkan
  `dom: { createContainer: true }` dan elemen `parent` ke config game.
- **Tombol nyangkut setelah dilepas, atau Left + Right saling membatalkan** → Phaser 3.90 sampai 4.3.0
  melewati event keyboard yang udah `defaultPrevented`, jadi listener di halaman host yang
  membatalkan `keyup` bikin tombol tetap dianggap ditekan. Cek listener host dan extension dulu
  sebelum ngutak-atik kode gerakan (diagnosisnya ada di reference).
- **Snippet Phaser 3 jalan tapi kelihatan salah di Phaser 4** → `preFX`/`postFX` dan `BitmapMask`
  berubah jadi filter (`obj.enableFilters()`, lalu `obj.filters.internal` / `.external`);
  `setMask()` dengan `GeometryMask` cuma jalan di Canvas dan di WebGL hanya kasih warning (pakai
  `obj.filters.internal.addMask(shape)`); `setPipeline('Light2D')` jadi `setLighting(true)`;
  `setTintFill(c)` cuma nge-log error, pakai `setTint(c).setTintMode(Phaser.TintModes.FILL)`;
  `Phaser.Math.TAU` sekarang 2π (pakai `Phaser.Math.PI_OVER_2` di tempat kode v3 maksudnya π/2) dan
  `Phaser.Math.PI2` udah dihapus (pakai `TAU`); `Geom.Point` udah dihapus (pakai
  `Phaser.Math.Vector2`).
- **`RenderTexture` atau `DynamicTexture` tetap kosong setelah `draw()` atau `fill()`** → Phaser 4
  mem-buffer perintah gambar; panggil `rt.render()` setelahnya (`preserve(true)` menyimpan
  perintahnya untuk `render()` berikutnya).
- **Custom pipeline, renderer plugin, `Mesh`, atau `Plane` Phaser 3 gagal di Phaser 4** → renderer-nya
  dibangun ulang; titik ekstensi pipeline lama dan objek `Mesh`/`Plane` udah nggak ada (4.2 menambah
  `Mesh2D` untuk segitiga datar bertekstur). Port dengan acuan panduan migrasi v4, jangan nyalin
  internal renderer. Rendering Canvas masih jalan tapi deprecated.
- **Pixel art buram atau berkedip halus** → set `pixelArt: true`; ini mematikan antialiasing dan
  menyalakan `roundPixels`, yang default-nya `false` di Phaser 4.
- **Layar hitam tanpa error** → nggak ada scene yang start, atau canvas nggak punya ukuran. Jalankan
  `game.scene.dump()` di console buat lihat daftar state scene.
- **`Cannot access 'BootScene' before initialization` di game satu file** (Firefox: `can't
  access lexical declaration 'BootScene' before initialization`; Safari: `Cannot access
  uninitialized variable.`) → `scene: [...]` di config mendaftar class yang dideklarasikan lebih
  bawah, padahal deklarasi `class` nggak di-hoist. Taruh class scene di atas config, atau bikin
  config setelah class-nya.
- **Dua canvas setelah hot reload atau remount React/Vue** → `new Phaser.Game` kedua jalan saat yang
  pertama masih hidup. Simpan satu instance dan panggil `game.destroy(true)` saat unmount;
  pembongkarannya selesai di frame berikutnya. Biarkan `noReturn` false, kalau nggak game baru nggak
  bisa start.

## References

- Baca [`references/scene-flow.md`](references/scene-flow.md) kalau transisi berperilaku aneh (pause
  vs sleep vs stop), listener numpuk setelah restart, key scene harus diganti, atau tombol nyangkut.

## Related skills

- `phaser-arcade-physics`: velocity, gravitasi, collider, overlap, dan group.
- `game-ui-ux`: aturan layout, scaling, dan fokus untuk HUD dan menu.
- `input-systems`: arsitektur input multi-device yang bisa di-rebind.
- `platformer`, `puzzle`, `tower-defense`: skill genre yang dibangun di atas Phaser.

## Version notes

Terakhir diverifikasi: 2026-12-14 terhadap Phaser 4.3.0.

- Di 4.3, camera follow menafsirkan lerp sebagai fraksi per frame 60 Hz dan mengompensasi waktu yang
  berlalu. Hapus kompensasi frame rate buatan sendiri saat migrasi, lalu bandingkan di 30/120 Hz.
- Loader mengambil snapshot base URL **saat mengantrekan** tiap file. Set dulu sebelum nambah file.
  Retry sekarang pakai backoff. Tunggu state siap dari scene, jangan sleep selama preload.
- Timeline menunggu tween-nya selesai. Kalau transisi nggak pernah jalan, cek ada tween tak terbatas
  atau nggak. Pakai `chain.removeTween(tween)` buat buang satu tween, `chain.remove()` buat chain-nya.
- Sumber: `npm view phaser dist-tags`,
  [Phaser 4 migration guide](https://github.com/phaserjs/phaser/blob/v4.0.0/changelog/v4/4.0/MIGRATION-GUIDE.md),
  [Phaser 3 to 4 article](https://phaser.io/news/2026/04/migrating-from-phaser-3-to-phaser-4-what-you-need-to-know),
  [4.3 migration notes](https://github.com/phaserjs/phaser/blob/v4.3.0/changelog/v4/4.3/CHANGELOG-v4.3.0.md),
  [DataManager](https://github.com/phaserjs/phaser/blob/v4.3.0/src/data/DataManager.js).
