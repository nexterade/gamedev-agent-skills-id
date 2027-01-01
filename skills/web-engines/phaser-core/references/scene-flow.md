# Alur scene Phaser (Phaser 4.3; lifecycle inti juga berlaku di 3.90)

Scene Manager menjalankan setiap scene lewat state machine kecil. Tahu kata kerja transisi mana
melakukan apa bakal mencegah bug Phaser yang paling umum: scene tersembunyi, state basi setelah
restart, dan event listener dobel.

Contents:

- Urutan lifecycle
- Kata kerja transisi (tabel dan patokan praktis)
- Bug state saat restart
- Listener dobel
- Menghapus atau mengganti scene
- Tombol nyangkut setelah dilepas (Phaser 3.90 sampai 4.3.0)

## Urutan lifecycle

Sebuah scene **di-boot sekali** (status `INIT`) dan bisa **di-start berapa kali pun**. Di tiap start ia
menjalankan:

```
start → (loading, if preload queued anything) → create → running
```

- `init(data)` — jalan pertama di setiap start. **Reset state khusus permainan di sini.**
- `preload()` — antrekan download aset. Opsional.
- `create(data)` — bangun game object; aset yang diantrekan di `preload` sekarang udah siap.
- `update(time, delta)` — dipanggil tiap frame selama scene `running`.

Objek `data` yang sama dioper ke `init` dan `create`, berasal dari
`scene.start(key, data)` / `scene.launch(key, data)`.

## Kata kerja transisi

| Method | Efek ke target | Efek ke pemanggil |
|--------|----------------|-------------------|
| `start(key, data)` | start (atau restart) | **stop** pemanggil |
| `launch(key, data)` | start paralel; **restart** kalau udah jalan | pemanggil tetap jalan |
| `run(key, data)` | wake kalau sleeping, resume kalau paused, selain itu (re)start | pemanggil tetap jalan |
| `switch(key)` | wake kalau sleeping, selain itu start (target yang paused di-restart) | **sleep** pemanggil |
| `pause(key?)` | berhenti update, tetap render | — |
| `resume(key?)` | lanjut update | — |
| `sleep(key?)` | berhenti update DAN render, state disimpan | — |
| `wake(key?)` | lanjutkan scene yang sleeping | — |
| `stop(key?)` | shutdown (membebaskan objek) | — |

Semua ini diantrekan: Scene Manager menerapkannya di awal step game berikutnya, jadi scene target belum
start di baris setelah `start`/`launch`.

Patokan praktis:

- **HUD/overlay** → `launch` sekali; `launch` atau `run` kedua selagi jalan akan me-restart-nya, jadi
  jaga dengan `this.scene.isActive('hud')`. Scene digambar sesuai urutan daftar scene, jadi ia ada di
  atas cuma kalau posisinya setelah scene gameplay di array config `scene`; kalau nggak, panggil
  `this.scene.bringToTop('hud')`. Toggle pakai `setVisible()` atau `sleep`/`wake`, jangan `start`.
- **Menu pause modal** → `pause` scene gameplay dan `launch` menunya; `resume` saat ditutup.
- **Title ⇄ gameplay yang dikunjungi berulang** → pilih `sleep`/`wake` (state tersimpan, start cuma
  sekali) daripada `stop`/`start` (selalu baru) kalau inisialisasi ulang mahal.

## Bug state saat restart

Scene adalah instance berumur panjang. Field yang di-set di constructor cuma di-set **sekali**, jadi
nilai terakhirnya bertahan setelah restart:

```js
// WRONG — gameOver stays true forever after the first game over.
export default class Play extends Phaser.Scene {
  constructor() {
    super('play');
    this.gameOver = false;   // runs once, never again
  }
}

// RIGHT — init() runs on every (re)start.
export default class Play extends Phaser.Scene {
  constructor() { super('play'); }
  init() { this.gameOver = false; }
}
```

Hal yang sama berlaku untuk array level module yang mengumpulkan game object: kosongkan saat
`shutdown`, atau isinya bakal menahan objek yang udah di-destroy dari permainan sebelumnya.

```js
create() {
  this.enemies = [];
  // Clean up when the scene stops so the next run starts empty.
  this.events.once('shutdown', () => { this.enemies.length = 0; });
}
```

## Listener dobel

Listener yang ditambah di `create` pada emitter **global** (registry, input manager, scene lain) selamat
dari restart scene dan menumpuk. Pilih salah satu:

- hapus saat `shutdown`, bahkan untuk `once`, kalau event-nya mungkin nggak pernah terjadi, atau
- pasang listener di emitter milik scene yang umurnya sama dengan pemakainya:

```js
create() {
  const onChange = (p, v) => this.refresh(v);
  this.registry.events.on('changedata-coins', onChange);
  this.events.once('shutdown', () => {
    this.registry.events.off('changedata-coins', onChange);
  });
}
```

## Menghapus atau mengganti scene

Key scene nggak bisa dipakai ulang sampai yang asli di-destroy. Untuk menukar instance di bawah key yang
sama, hapus setelah ia selesai shutdown:

```js
this.scene.remove('level'); // remove by key
// then later
this.scene.add('level', NewLevelScene, true); // true = autostart
```

Alternatif praktis daripada mengatur-atur key: simpan key level aktif di registry, lalu add/remove
berdasarkan nilai itu.

## Tombol nyangkut setelah dilepas (Phaser 3.90 sampai 4.3.0)

Keyboard manager melewati event yang udah ditandai `defaultPrevented`. Dengan event target default
`window`, listener halaman host yang lebih awal dalam propagasi bisa membatalkan `keyup` sebelum Phaser
menanganinya. `Key` yang dilacak jadi tetap `isDown`; arah yang berlawanan bisa saling membatalkan dan
tekanan berikutnya kehilangan down edge-nya. Ini berlaku di 3.90.0 dan 4.0.0–4.3.0; cek source-nya di
versi lain.

1. Periksa `keydown` dan `keyup` di window capture dan di keyboard target yang dikonfigurasi. Bandingkan
   `event.code`, `event.defaultPrevented`, dan state key yang dilacak.
2. Matikan sementara handler keyboard host dan tes dengan extension dinonaktifkan. Hapus atau
   persempit handler yang membatalkan release untuk tombol milik game.
3. Setelah gangguannya hilang, panggil `this.input.keyboard.resetKeys()` di Scene yang terdampak sekali
   untuk membersihkan key basi yang dilacak. Memanggilnya tiap frame bakal merusak input yang ditahan.
   Phaser udah me-reset key ini saat game blur, Scene pause, dan Scene sleep; menambah reset blur lagi
   saja nggak memperbaiki release yang dibatalkan selagi game tetap fokus.

Untuk reproduksi lokal dengan keyboard target default, daftarkan listener ini sementara, tekan dan lepas
tombol panah, lalu periksa nilai `isDown`-nya:

```js
const cancelRelease = (event) => {
  if (event.code === 'ArrowLeft') event.preventDefault();
};
document.addEventListener('keyup', cancelRelease);
// After inspecting the stuck key, remove the diagnostic listener:
// document.removeEventListener('keyup', cancelRelease);
// Then reset the affected Scene's keys once as described above.
```

Kalau host nggak bisa diubah, ganti penanganan keyboard secara sengaja: konfigurasikan Game dengan
`input: { keyboard: false }`, hapus `createCursorKeys()` dan panggilan keyboard plugin lainnya, dan
pegang sendiri capture listener `window` untuk `keydown`/`keyup`. Pembaca pengganti butuh kontrak ini:

- Lacak tombol yang ditahan lewat `event.code`; latch edge press/release sampai sebuah tick simulasi
  mengonsumsinya, supaya tap singkat di antara tick tetap tercatat. Tekan edge `keydown` berulang selagi
  tombol ditahan.
- Bersihkan state tahanan dan edge yang pending saat blur atau dokumen tersembunyi. Bersihkan dan
  tangguhkan input gameplay saat Scene pause/sleep, lanjutkan dengan bersih saat resume/wake, dan hapus
  listener DOM dan Scene saat shutdown supaya restart nggak menggandakannya.
- Batasi capture ke tombol milik game selama gameplay memegang fokus; biarkan text field, konten
  editable, dan shortcut browser tetap bisa dipakai. Proses release untuk tombol yang udah ditahan
  sekalipun fokus berpindah sebelum dilepas.
- Tes tap singkat, arah berlawanan, key repeat, kehilangan fokus, pause/resume, sleep/wake, dan restart
  Scene. Capture melihat event sebelum pembatalan belakangan, tapi nggak bisa memulihkan event yang
  diblokir oleh `stopImmediatePropagation()` yang lebih awal.

Sumber utama: Phaser 4.3.0
[KeyboardManager](https://github.com/phaserjs/phaser/blob/v4.3.0/src/input/keyboard/KeyboardManager.js)
dan [KeyboardPlugin](https://github.com/phaserjs/phaser/blob/v4.3.0/src/input/keyboard/KeyboardPlugin.js).
