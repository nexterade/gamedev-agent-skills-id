---
name: phaser-arcade-physics
description: >
  Phaser 4 Arcade Physics movement and collision: bodies, velocity, gravity, colliders vs
  overlaps, groups and bullet pools. Use for a Phaser platformer or top-down controller, or a
  sprite that ignores physics, onFloor() always false or bodies passing through walls. Not for
  scenes and the loader (`phaser-core`), coyote time (`platformer`) or tunnelling theory
  (`physics-tuning`).
---

# Phaser 4 Arcade Physics

Gerakin dan tabrakkan sprite pakai engine Arcade milik Phaser: persegi axis-aligned dan lingkaran,
tanpa rotasi saat collision, tanpa joint. Itu cukup buat kebanyakan platformer, shooter, dan game
top-down, dan cepat. Proyek baru menargetkan **Phaser 4.3**. Cek versi terpasang sebelum ngedit proyek
yang udah ada. Kalau game butuh engsel, pegas, slope, atau poligon yang berputar, fisika Matter adalah
engine terpisah buat itu, dan body-nya nggak pernah bertabrakan dengan body Arcade.

## Kapan dipakai

- Gerakan platformer atau top-down, gravitasi, mantul, batas world, serta collision atau overlap antara
  sprite, group, dan layer tilemap.
- Config punya `physics: { default: 'arcade' }`, atau kodenya memanggil `this.physics.add.*`,
  `body.setVelocity`, atau `this.physics.add.collider`.
- Bukan buat struktur scene dan loading (`phaser-core`), aturan rasa lompat seperti coyote time
  (`platformer`), atau fixed timestep dan tunnelling secara umum (`physics-tuning`).

## Alur kerja

1. **Aktifkan world dengan debug draw menyala**: `physics: { default: 'arcade', arcade: {
   gravity: { x: 0, y: 600 }, debug: true } }`. Garis luar body dan garis velocity langsung menjawab
   kebanyakan pertanyaan "kenapa nggak nabrak". Matikan debug sebelum rilis.
2. **Bikin body lewat physics factory**: `this.physics.add.sprite` (dynamic),
   `this.physics.add.staticImage` atau `staticGroup` (dinding dan lantai), atau
   `this.physics.add.existing(obj)` untuk objek yang udah kamu buat.
3. **Gerakin body dynamic lewat body-nya** pakai velocity, acceleration, dan gravitasi. Nulis `x`/`y`
   langsung bikin body teleport melewati collider.
4. **Daftarkan tiap `collider` dan `overlap` sekali di `create`.** Collider memisahkan body; overlap
   cuma melaporkan kontak (pickup, trigger, hurtbox).
5. **Pakai group** biar satu collider mencakup banyak objek, dan pool proyektil dengan `maxSize`.
6. **Verifikasi** dengan probe di [Verify](#verify).

## Patterns

### 1. Aktifkan Arcade Physics

```js
const config = {
  type: Phaser.AUTO,
  width: 800,
  height: 600,
  physics: {
    default: 'arcade',
    arcade: {
      gravity: { x: 0, y: 600 }, // top-down games use { x: 0, y: 0 }
      debug: true,               // body outlines and velocity while building
    },
  },
  scene: [PlayScene],
};
```

### 2. Gerakan top-down

```js
update() {
  const speed = 220;
  const body = this.player.body;
  body.setVelocity(0);
  if (this.cursors.left.isDown) body.setVelocityX(-speed);
  if (this.cursors.right.isDown) body.setVelocityX(speed);
  if (this.cursors.up.isDown) body.setVelocityY(-speed);
  if (this.cursors.down.isDown) body.setVelocityY(speed);
  body.velocity.normalize().scale(speed); // diagonals at the same speed (zero stays zero)
}
```

### 3. Platformer dengan cek lantai

```js
create() {
  this.platforms = this.physics.add.staticGroup();
  this.platforms.create(400, 568, 'ground');

  this.player = this.physics.add.sprite(100, 450, 'player');
  this.player.setCollideWorldBounds(true);
  this.player.body.setSize(20, 36, true); // hitbox tighter than the art, centred

  this.physics.add.collider(this.player, this.platforms); // once, here
  this.cursors = this.input.keyboard.createCursorKeys();
}

update() {
  const onGround = this.player.body.blocked.down; // same as body.onFloor()
  const dir = (this.cursors.right.isDown ? 1 : 0) - (this.cursors.left.isDown ? 1 : 0);
  this.player.setVelocityX(dir * 160);
  const jumpPressed = Phaser.Input.Keyboard.JustDown(this.cursors.up);
  if (jumpPressed && onGround) this.player.setVelocityY(-450);
}
```

### 4. Collider vs overlap

```js
// Push apart, then react.
this.physics.add.collider(this.player, this.enemies, (player, enemy) => this.hurt(player, enemy));

// Detect only. The optional 4th argument returns false to skip a pair before the callback.
this.physics.add.overlap(this.player, this.coins, (player, coin) => {
  coin.disableBody(true, true); // deactivate and hide; the group can reuse it
  this.registry.inc('score', 10);
});
```

### 5. Proyektil dengan pool

```js
create() {
  this.bullets = this.physics.add.group({ defaultKey: 'bullet', maxSize: 30 });
}

fire(x, y) {
  const bullet = this.bullets.get(x, y); // an inactive member, or a new one under maxSize
  if (!bullet) return;                   // every bullet is in flight
  bullet.enableBody(true, x, y, true, true);
  bullet.body.setAllowGravity(false);
  bullet.setVelocityY(-500);
}

update() {
  // Return off-screen bullets to the pool, or firing stops after 30 shots.
  for (const bullet of this.bullets.getChildren()) {
    if (bullet.active && bullet.y < -32) bullet.disableBody(true, true);
  }
}
```

## Verify

1. `npm run build` (atau `npx tsc --noEmit`) lolos.
2. Di game yang lagi jalan, tunggu sampai mendarat, tekan dan **tahan** lompat, lalu pastikan cuma ada
   satu lompatan dan pendaratannya stabil. Dengan `window.game` khusus tes di Playwright:

```js
const grounded = () => window.game?.scene.getScene('play')?.player?.body?.blocked.down;
await page.waitForFunction(grounded);
await page.keyboard.down('ArrowUp');
try {
  await page.waitForFunction(() => window.game.scene.getScene('play').player.body.velocity.y < 0);
  await page.waitForFunction(grounded);
  await page.waitForFunction(() => window.game.scene.getScene('play').player.body.velocity.y === 0);
} finally {
  await page.keyboard.up('ArrowUp');
}
```

3. Amati hitbox dengan `debug: true`. Tembak lebih banyak dari ukuran pool, lalu pastikan ukuran group
   berhenti naik dan anggota yang inactive bisa ditembakkan lagi. Periksa capture debug buat cari garis
   luar yang nggak pas, lalu matikan debug.

## Gotchas

- **Menahan lompat bikin lompat lagi saat mendarat** → baca `JustDown` di setiap update sebelum cek
  lantai. Short-circuit dengan `onGround && JustDown(key)` bisa bikin tekanan di udara nggak
  terkonsumsi sampai mendarat. Buat jendela waktu eksplisit kalau mau jump buffer.
- **Sprite nggak kena fisika** → dibuat pakai `this.add.sprite`, jadi nggak punya body. Pakai
  `this.physics.add.sprite` atau `this.physics.add.existing(obj)`.
- **`onFloor()` selalu false** → nggak ada tempat mendarat: tambahkan `collider` dengan lantai, dan cek
  gravitasi menyala. Mendarat di body dynamic biasa nggak mengisi `blocked`; bikin platform static,
  immovable (`setImmovable(true)`), atau non-pushable (`setPushable(false)`).
- **Player mendorong platform** → platformnya body dynamic; pakai `staticGroup`, atau
  `setImmovable(true)` buat platform bergerak.
- **Player merosot dari platform bergerak** → tween menggerakkan sprite, bukan body-nya, jadi
  penumpangnya ketinggalan. Di listener `this.physics.world.on('worldstep', (dt) => ...)` panggil
  `platform.body.setVelocityX((nextX - platform.body.center.x) / dt)`. Arcade lalu membawa
  penumpangnya, jadi jangan gerakin player juga. Tween dengan `setDirectControl()` menjatuhkan
  penumpang kalau game jalan di bawah 60 fps. Di physics group, oper juga `frictionX: 1`; default-nya
  0.
- **Overlap dengan layer tilemap menyala di mana-mana** → ia melaporkan setiap tile di bawah body,
  termasuk yang kosong (`index` -1). Cek `tile.index` atau sebuah property di callback.
- **Setting bounce atau gravitasi hilang** → menambahkan sprite ke physics group me-reset body-nya ke
  config group. Taruh nilainya di config, atau set setelah ditambahkan.
- **Body static dipindah tapi collision-nya masih di posisi lama** → body static nggak mengikuti game
  object-nya. Panggil `body.updateFromGameObject()` (atau `refreshBody()` di objeknya).
- **Peluru cepat tembus dinding tipis** → Arcade nggak punya swept collision, jadi body yang bergerak
  lebih jauh dari tebal dinding dalam satu step akan melewatinya. Tebalkan body dinding, batasi speed
  dengan `setMaxVelocity`, atau naikkan `arcade.fps` di atas default 60 dengan biaya CPU.
- **Body berhenti bertabrakan setelah ditambah collision category** → sepasang body cuma tabrakan kalau
  mask tiap sisi memuat category sisi lainnya, dan body yang nggak disentuh tetap pakai mask `1`.
  Perlebar juga mask sisi satunya, dan set group serta anggotanya secara terpisah (lihat reference).
- **Drag nggak ngefek selagi tombol ditahan** → Arcade cuma menerapkan drag di sumbu dengan
  acceleration nol; set acceleration ke 0 saat input berhenti.
- **Collider berlipat ganda dan game melambat** → `collider`/`overlap` dipanggil di `update`, nambah
  yang baru tiap frame. Daftarkan sekali di `create`; matikan dengan `collider.active = false`.
- **Pool berhenti ngasih peluru** → anggotanya disembunyikan tapi nggak pernah di-disable, jadi masih
  dihitung aktif. Daur ulang dengan `disableBody(true, true)`.

## References

- Baca [`references/bodies-and-collision.md`](references/bodies-and-collision.md) saat nyetel drag,
  bounce, atau max velocity, membentuk hitbox dengan `setSize`/`setCircle`/`setOffset`, menyaring
  pasangan dengan collision category atau process callback, membaca `touching` vs `blocked`, atau
  mendengarkan event `worldbounds`.

## Related skills

- `phaser-core`: config game, scene, loader, dan kamera.
- `platformer`: coyote time, jump buffering, tinggi lompat variabel, dan struktur level.
- `physics-tuning`: rasa gerak, timestep, tunnelling, dan jitter yang netral engine.
- `level-design`: layout tile dan platform yang ditabrak body ini.

## Version notes

Terakhir diverifikasi: 2026-12-14 terhadap Phaser 4.3.0. Gotcha platform bergerak, overlap tilemap,
dan default group dijalankan di 4.3.0 pada 2026-12-27.

- 4.3 bisa memisahkan collision group dengan urutan berbeda. Untuk pickup yang bersamaan, kumpulkan
  pasangan unik, lalu selesaikan seri pakai game ID yang stabil kalau urutan mengubah hasil. Factory
  group sekarang menghormati config yang dioper bareng child yang udah ada. Cek ulang setting body
  yang diwarisi. Threshold resting Matter yang baru nggak berpengaruh ke Arcade.
- Dicek di source v4.3.0: `arcade.fps` default 60 dan `fixedStep` true; body, body static, dan static
  group mulai di category 1 dengan mask 1; mask dynamic group `2147483647` (bit 0–30), jadi category
  ke-32 yang diizinkan `nextCategory()` (bit 31) ada di luarnya; drag cuma berlaku saat acceleration
  nol.
- Sumber: [Arcade World.js](https://github.com/phaserjs/phaser/blob/v4.3.0/src/physics/arcade/World.js),
  [Arcade Body.js](https://github.com/phaserjs/phaser/blob/v4.3.0/src/physics/arcade/Body.js),
  [4.3 changes](https://github.com/phaserjs/phaser/releases/tag/v4.3.0),
  `npm view phaser dist-tags`.
