# Anatomi body Arcade & detail collision (Phaser 4.3)

Pendalaman soal `Body` Arcade dan sistem collision. `SKILL.md` membahas jalur umum; buka file ini saat
nyetel rasa gerak, membentuk hitbox, atau menyaring collision.

Contents:

- Body dynamic vs static
- Property gerakan (tabel)
- Hitbox custom
- Collider, overlap, dan callback
- State kontak (`touching`, `blocked`, `wasTouching`)
- Batas world
- Collision category & mask
- Debugging

## Body dynamic vs static

- **Dynamic** (`this.physics.add.sprite`, `image`, `group`): digerakkan velocity, acceleration, drag,
  dan gravitasi; terdorong oleh collision.
- **Static** (`staticImage`, `staticSprite`, `staticGroup`): nggak pernah gerak, nggak pernah terdorong.
  Lebih murah. Pakai untuk lantai, dinding, platform. Setelah memindahkan game object induknya, panggil
  `body.updateFromGameObject()` (atau `gameObject.refreshBody()`) supaya body sinkron lagi — body static
  **nggak** mengikuti induknya secara otomatis.

Bikin body dynamic berperilaku seperti dinding dengan `body.setImmovable(true)`; ia tetap ada di
simulasi tapi nggak akan tergeser oleh collision.

## Property gerakan

| Property | Setter | Catatan |
|----------|--------|---------|
| velocity | `setVelocity(x, y)` / `setVelocityX/Y` | piksel per detik |
| acceleration | `setAcceleration(x, y)` | piksel/detik²; terakumulasi ke velocity |
| gravity | `setGravity(x, y)` | ditambahkan di atas gravitasi world |
| drag | `setDrag(x, y)` | perlambatan px/sec², diterapkan cuma saat sumbu itu tanpa acceleration; dengan `setDamping(true)` nilainya jadi porsi velocity yang dipertahankan per detik (misalnya `0.05`) |
| max velocity | `setMaxVelocity(x, y)` | batasi kecepatan |
| bounce | `setBounce(x, y)` | 0 = berhenti saat kena, 1 = mantul penuh |
| friction | `setFriction(x, y)` | porsi gerakan yang diteruskan ke body penumpang |

`body.stop()` menolkan velocity, acceleration, dan speed dalam satu panggilan.
`body.reset(x, y)` men-teleport body dan menghapus gerakan.

Total gravitasi pada body = `world.gravity + body.gravity`. Matikan gravitasi world untuk satu body
dengan `body.setAllowGravity(false)` (berguna buat musuh terbang).

## Hitbox custom

Body default-nya seukuran frame sprite. Rapatkan ke art-nya:

```js
sprite.body.setSize(20, 36, true);   // width, height, center on the frame
sprite.body.setOffset(6, 4);         // nudge the box within the frame
sprite.body.setCircle(16);           // circular body of radius 16
```

Argumen ketiga `setSize` memusatkan ulang body; oper `false` buat mempertahankan offset di `(0, 0)` dan
atur posisinya sendiri dengan `setOffset`.

## Collider, overlap, dan callback

```js
const collider = this.physics.add.collider(
  objectsA, objectsB,
  collideCallback,   // (objA, objB) => {}   runs after separation
  processCallback,   // (objA, objB) => boolean  return false to skip this pair
  this               // callback context
);

collider.active = false;                 // temporarily disable
this.physics.world.removeCollider(collider); // remove entirely
```

`overlap(...)` punya signature yang sama tapi nggak pernah memisahkan body — pakai untuk pickup,
hurt-box, dan trigger. `processCallback` yang mengembalikan `false` membuang pasangan itu sebelum
callback utama (misalnya mengabaikan collision dengan unit sekutu).

`objectsA`/`objectsB` masing-masing bisa berupa satu game object, array, atau physics group, jadi satu
panggilan bisa menyambungkan "semua peluru vs semua musuh".

## State kontak

Setelah step fisika, tiap body memberi tahu sisi mana yang bersentuhan:

```js
body.blocked.down   // can't move down: bounds, tile, or a blocking body below
body.touching.left  // touching another body on the left this step
body.onFloor()      // shorthand for blocked.down
body.onWall()       // blocked.left || blocked.right
body.wasTouching    // touching state from the previous step (edge detection)
```

`touching` di-set untuk kontak body apa pun. `blocked` artinya body nggak bisa bergerak lebih jauh ke
arah itu: batas world, tile yang bertabrakan, body immovable, static, atau non-pushable
(`sprite.setPushable(false)`), atau body yang dirinya sendiri terblokir (peti yang diam di lantai).
Makanya `blocked.down`/`onFloor()` jalan sebagai cek lantai di platform `staticGroup`, tapi tetap
`false` saat mendarat di body dynamic biasa di udara. Bandingkan `touching` dengan `wasTouching` buat
mendeteksi frame pertama benturan (misalnya memutar suara sekali saat mendarat).

## Batas world

```js
this.physics.world.setBounds(0, 0, 1600, 1200);        // simulation bounds
body.setCollideWorldBounds(true);                       // clamp this body
body.onWorldBounds = true;                              // emit events at edges
this.physics.world.on('worldbounds', (b, up, down, left, right) => { /* ... */ });
```

## Collision category & mask

Setiap body mulai di category `1` dengan mask `1`, jadi semua bertabrakan dengan semua. Sepasang body
cuma dites kalau mask **tiap** sisi memuat category sisi lainnya. Karena itu, memindahkan body ke
category baru juga memutusnya dari semua body yang belum kamu sentuh, karena mask mereka masih `1`:

```js
const WORLD  = 1;                                  // the default category
const PLAYER = this.physics.nextCategory();        // 2, 4, 8, ... (keep to 31 categories; see below)
const ENEMY  = this.physics.nextCategory();

player.setCollisionCategory(PLAYER);
player.setCollidesWith([WORLD, ENEMY]);            // keep the untouched ground

// The ground still has mask 1, so it would now ignore PLAYER: widen it too.
ground.setCollidesWith([WORLD, PLAYER, ENEMY]);    // or ground.resetCollisionCategory()
```

Kalau salah satu sisi collider adalah group, category dan mask milik group dicek **dan** milik tiap
anggotanya. Nilai group nggak disalin ke anggota, jadi set dua-duanya:

```js
enemies.setCollisionCategory(ENEMY).setCollidesWith([WORLD, PLAYER]);
const enemy = enemies.create(600, 400, 'enemy');   // and every other member
enemy.setCollisionCategory(ENEMY).setCollidesWith([WORLD, PLAYER]);
```

Dynamic physics group mulai dengan mask `2147483647` (bit 0–30); static group dan semua body mulai
dengan mask `1`. `resetCollisionCategory()` men-set category `1` dan mask yang sama itu ("bertabrakan
dengan semua"), yang lebih lebar daripada default body baru. Phaser mendokumentasikan 32 category, tapi
yang ke-32 (`nextCategory()` mengembalikan bit 31, `-2147483648`) ada di luar mask itu: tetap di 31 atau
set mask secara eksplisit. Kalau cuma perlu melewati beberapa pasangan, `processCallback` yang
mengembalikan `false` lebih simpel daripada category.

## Debugging

Selama membangun, aktifkan `arcade.debug: true` buat merender persegi body, garis luar body static, dan
vektor velocity. Default untuk body baru di seluruh world ditaruh di config arcade (`debugShowBody`,
`debugShowStaticBody`, `debugShowVelocity`, semuanya `true` secara default); override satu body dengan
`setDebug`:

```js
// physics: { arcade: { debug: true, debugShowVelocity: false } }  // default for new bodies
gameObject.setDebug(true, true, 0x00ff00);   // this body: showBody, showVelocity, color
```

Matikan debug di build rilis; overlay-nya punya biaya nyata per frame.
