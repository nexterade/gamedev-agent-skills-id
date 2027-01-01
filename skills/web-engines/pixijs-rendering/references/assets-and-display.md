# Aset & display object PixiJS v8

Pendalaman soal pipeline aset v8 dan tipe display object selain `Sprite`. `SKILL.md` membahas jalur boot
dan scene graph; file ini melengkapi soal tekstur dan hal lain yang kamu gambar.

Contents:

- Sistem `Assets` (alias, sprite sheet, loading di background, unloading)
- Setting tekstur
- Tipe display object: `AnimatedSprite`, `Graphics`, `Text` dan `BitmapText`,
  `TilingSprite`, `ParticleContainer`
- Filter
- Cleanup (opsi destroy, `cacheAsTexture`, pembongkaran app, context loss)

## Sistem `Assets` (v8)

`Assets` menggantikan `Loader` v7. Ia meng-cache berdasarkan URL/alias, jadi memanggil `Assets.load` dua
kali untuk source yang sama langsung selesai di kali kedua.

```js
import { Assets } from 'pixi.js';

// Single asset.
const tex = await Assets.load('assets/hero.png');

// Register aliases up front, load later by name.
Assets.add({ alias: 'hero', src: 'assets/hero.png' });
const hero = await Assets.load('hero');

// Load several at once (object form keeps results keyed).
const sheet = await Assets.load([ 'a.png', 'b.png' ]);

// Background-load without blocking, then `load` resolves instantly when needed.
Assets.backgroundLoad(['level-2-bg.png']);

// Free GPU + CPU memory when a screen is done.
await Assets.unload('hero');
```

Tipe source yang didukung mencakup gambar, JSON sprite sheet (atlas), bitmap font, web font, dan audio
(dengan loader yang tepat terpasang). Atlas dimuat sebagai `Spritesheet`; akses frame berdasarkan nama:

```js
const sheet = await Assets.load('assets/characters.json'); // TexturePacker JSON
const idle = new Sprite(sheet.textures['hero_idle.png']);
const runFrames = sheet.animations['hero_run'];            // Texture[] for animation
```

## Setting tekstur

```js
import { Rectangle, Texture } from 'pixi.js';

texture.source.scaleMode = 'nearest';  // crisp pixel art ('linear' is the default)
const sub = new Texture({ source: texture.source, frame: new Rectangle(0, 0, 16, 16) });
```

`Texture` adalah view ke sebuah `TextureSource` (resource GPU). Banyak `Texture` bisa berbagi satu
source — begitulah atlas menghindari upload tambahan.

Di v8, `Texture.from(id)` cuma membaca cache Assets; ia nggak fetch URL. Panggil `await Assets.load(url)`
dulu (pakai nilai kembaliannya), atau `Texture.from` dari source yang udah dimuat.

## Tipe display object

### AnimatedSprite

```js
import { AnimatedSprite } from 'pixi.js';
const anim = new AnimatedSprite(sheet.animations['hero_run']);
anim.animationSpeed = 0.2;   // fraction of a frame per ticker tick
anim.play();
app.stage.addChild(anim);
```

### Graphics (gambar vektor)

v8 pakai API fluent yang retained: definisikan bentuknya, lalu panggil fill/stroke.

```js
import { Graphics } from 'pixi.js';
const g = new Graphics()
  .roundRect(0, 0, 120, 60, 12)
  .fill(0x4488ff)
  .stroke({ width: 2, color: 0xffffff });
app.stage.addChild(g);
```

(Di v7 urutannya `beginFill` → gambar → `endFill`; v8 menggambar bentuk dulu, baru di-fill/stroke.)

### Text & BitmapText

```js
import { Text, TextStyle } from 'pixi.js';
const score = new Text({
  text: 'Score: 0',
  style: new TextStyle({ fontFamily: 'Arial', fontSize: 24, fill: '#ffffff' }),
});
```

Pakai `BitmapText` untuk string yang sering berubah (counter HUD): ia memakai ulang tekstur glyph, bukan
me-raster yang baru di tiap perubahan.

### TilingSprite (background scrolling)

```js
import { TilingSprite } from 'pixi.js';
const bg = new TilingSprite({ texture: skyTexture, width: app.screen.width, height: app.screen.height });
app.ticker.add((t) => { bg.tilePosition.x -= 0.5 * t.deltaTime; });
```

### ParticleContainer (banyak sprite sederhana)

Untuk ribuan sprite murah dengan tekstur sama (peluru, partikel), `ParticleContainer` menukar fitur
per-child dengan throughput. Di v8 ia menampung instance `Particle` yang ditambah lewat `addParticle`
(bukan `Sprite` lewat `addChild`), dan kamu mendeklarasikan field per-partikel mana yang berubah saat
runtime lewat `dynamicProperties`, supaya cuma itu yang di-upload ulang tiap frame:

```js
import { ParticleContainer, Particle, Rectangle } from 'pixi.js';

const container = new ParticleContainer({
  // Static fields are uploaded once; mark only what actually changes as dynamic.
  dynamicProperties: { position: true, rotation: true, color: false },
  // It does not measure its particles: give it bounds by hand (see below).
  boundsArea: new Rectangle(0, 0, app.screen.width, app.screen.height),
});
app.stage.addChild(container);

const p = new Particle(bulletTexture);
p.x = 100; p.y = 50;
container.addParticle(p);   // NOT container.addChild(new Sprite(...))
```

Particle itu record ringan, bukan display object penuh: nggak ada child, event per-partikel, atau filter.
Jaga semua particle di satu tekstur bersama (satu frame atlas) supaya batch nggak pernah putus.

`ParticleContainer` melaporkan bounds kosong (0, 0, 0, 0) untuk menghemat kerja. Tanpa `boundsArea`,
`getBounds()` kosong dan container-nya lenyap begitu `cullable`; set `boundsArea` ke area yang dicakup
partikel. Hit test miliknya juga membaca bounds kosong itu, jadi supaya container bisa diklik, kasih
`hitArea` (misalnya `Rectangle` yang sama).

## Filter

Filter adalah efek post-process GPU yang diterapkan ke sebuah display object dan child-nya:

```js
import { BlurFilter } from 'pixi.js';
container.filters = [new BlurFilter({ strength: 4 })];
```

Filter merender subtree ke tekstur sementara, jadi makan memori dan fill rate — pakai seperlunya dan
lepas (`obj.filters = null`) kalau nggak dibutuhkan.

## Cleanup

- `removeChild(child)` melepas tapi **nggak** membebaskan memori GPU.
- `child.destroy()` membebaskan display object; oper opsi buat sekalian men-destroy teksturnya:
  `sprite.destroy({ texture: true, textureSource: true })`.
- Destroy seluruh subtree dengan `container.destroy({ children: true })`; container dengan
  `cacheAsTexture()` aktif melepas tekstur cache-nya sebagai bagian dari `destroy()`.
  (`cacheAsBitmap` dari v7 diganti nama jadi method `cacheAsTexture()`.)
- `Assets.unload(urlOrAlias)` membebaskan memori GPU/CPU dari aset yang dimuat.
- Membongkar seluruh app buat dibuat ulang di tab yang sama: pakai
  `app.destroy({ removeView: true, releaseGlobalResources: true })`. Tanpa `releaseGlobalResources`,
  batch/tekstur yang di-pool tetap hidup dan merusak app berikutnya.
- Saat context loss WebGL/WebGPU, tekstur dipulihkan dari source-nya; simpan source-nya (atau siap muat
  ulang) untuk apa pun yang dibuat saat runtime.
