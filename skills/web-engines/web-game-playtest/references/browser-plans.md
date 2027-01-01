# Browser replay plans

## Contents

- [Setup](#setup)
- [Canvas dan touch](#canvas-dan-touch)
- [Aksi](#aksi)
- [Mengikuti jalur](#mengikuti-jalur)
- [Meninjau gerakan](#meninjau-gerakan)
- [Mengulang dengan aman](#mengulang-dengan-aman)

## Setup

Plan itu data JSON. Runner nggak mengeksekusi JavaScript dari plan dan nggak menjalankan server. Pakai
CSS selector yang unik di dokumen utama. Tunggu state yang bisa diamati sebelum mengirim input
berikutnya. Set `--timeout-ms 15000` untuk step tertentu yang lebih lambat. Startup browser pakai launch
timeout terpisah milik Playwright. Pilih `--channel chrome` atau `--channel msedge` buat pakai browser
terpasang di context baru. Default-nya Chromium bawaan versi Playwright yang terpasang.

## Canvas dan touch

Kalau game udah mengekspos snapshot state read-only, pakai itu. Kalau nggak, pilih assertion DOM yang
terlihat atau tes milik game sendiri. Untuk canvas tanpa state yang bisa diakses, adapter **khusus tes**
di fixture bisa mengekspos beberapa nilai stabil. Jangan bawa ke build rilis.

```js
// Install in the test entry point, where run refers to the current game.
window.render_game_to_text = () => JSON.stringify({
  phase: run.phase,
  lives: run.lives,
  docked: run.boat.isDocked,
});
```

`expectState` menunggu field level teratas yang disebut cocok persis. Nilainya harus string, angka,
boolean, atau null. Pakai milestone yang stabil, bukan koordinat persis yang terus bergerak. `tap` atau
`holdTouch` butuh `"touch": true`. Ini mengaktifkan penanganan sentuh dan viewport mobile di Chromium.
Cek meta tag viewport game kalau halamannya kelihatan ter-zoom out. Sebuah titik adalah selector dan dua
pecahan dari 0 inklusif sampai 1 eksklusif, diukur dari kiri dan atas padding box elemen yang nggak
di-transform. Petakan dulu letterboxing kalau ada.

```json
{
  "viewport": [390, 844],
  "touch": true,
  "steps": [
    {"visible": "canvas"},
    {"expectState": {"phase": "ready"}},
    {"tap": ["canvas", 0.5, 0.75]},
    {"expectState": {"phase": "sailing", "docked": false}},
    {"capture": "underway"}
  ]
}
```

## Aksi

Tiap step adalah satu objek dengan tepat satu key. Sertakan input. Setelah aksi atau reload terakhir,
cek sebuah ekspektasi dan capture satu frame. Kamu boleh melepas tombol yang ditahan di antara cek dan
gambar. Jangan pernah taruh secret di plan. Runner menyimpannya untuk replay.

| Key | Nilai |
|---|---|
| `visible` | Tunggu satu elemen terlihat yang cocok dengan CSS selector. |
| `expectText` | Pasangan CSS selector dan teks ter-render yang persis setelah di-trim. |
| `expectState` | Subset dari JSON yang dikembalikan `window.render_game_to_text()`. |
| `press` | Key atau chord Playwright, misalnya `Enter` atau `Shift+ArrowRight`. |
| `down`, `up` | Tahan sebuah tombol dan lepas belakangan di plan yang sama. |
| `click`, `tap` | Selector untuk titik tengah atau `[selector, x, y]` untuk sebuah titik. |
| `hold` | `["Space", 400]` menahan 400 milidetik, lalu melepas. |
| `holdTouch` | `["canvas", 0.5, 0.75, 400]` menahan satu jari di situ selama 400 milidetik. |
| `drag` | `{"path": ["#seed", "#pot"], "ms": 700}` menggeser mouse atau satu jari melewati jalur. |
| `reload` | `true` reload di context yang sama. Lepas dulu tombol yang ditahan. |
| `capture` | Label pendek unik huruf kecil, misalnya `second-run`. Menulis PNG viewport. |

Durasi hold dan drag berupa milidetik bulat dari 1 sampai 10,000. Ini pakai jam nyata dan bisa bervariasi
saat beban tinggi. Pakai untuk aksi pemain yang berwaktu. Untuk loading level, tunggu state yang bisa
diamati. `hold` mengirim key down dan up. Untuk tes key repeat gaya OS, kirim event key-down tambahan
dengan Playwright dan cek ada aksi ekstra yang nggak diinginkan atau nggak.

## Mengikuti jalur

Pakai drag buat menggambar garis, swipe di papan, atau menyetir dengan virtual stick. Set
`"touch": true` untuk satu jari. Sebuah jalur punya 2–64 titik, masing-masing berupa selector untuk
titik tengah elemen atau selector dengan dua pecahan. Rute pakai posisi awal, dengan waktu yang sama per
segmen. Jaga semua titik terlihat sekaligus.

```json
{
  "viewport": [390, 844],
  "touch": true,
  "steps": [
    {"expectText": ["#result", "Ready"]},
    {"drag": {"path": [["canvas", 0.2, 0.7], ["canvas", 0.5, 0.3], ["canvas", 0.8, 0.7]], "ms": 800}},
    {"expectText": ["#result", "Connected"]},
    {"capture": "connected"}
  ]
}
```

## Meninjau gerakan

Dengan `--video`, runner juga menyimpan `replay.webm`, termasuk saat assertion gagal. Playwright butuh
binary FFmpeg-nya (`npx playwright install ffmpeg` kalau belum ada). Periksa tanda masalah pertama,
aksinya, dan responsnya. Skor akhir yang benar bisa menyembunyikan lompatan satu frame atau petunjuk yang
muncul setelah pemain kena. Playwright men-scale videonya dan nggak merekam suara. Pakai PNG untuk detail
halus, capture audio terpisah untuk timing dengan suara, dan profiler untuk frame time. Proses merekam
sendiri bisa memperlambat game.

## Mengulang dengan aman

Untuk cek save lokal, dapatkan skor, reload, lalu periksa. Coba skor yang lebih rendah dan reload lagi.
Tiap pemanggilan membuka profil browser baru. Upgrade dari file lama butuh tes terpisah pakai salinan
sekali pakai di path yang sama.

Untuk CI, pin dependency browser proyek dan install browser yang cocok sebelum menjalankan plan. Arsipkan
kegagalan sekaligus keberhasilan. Pakai direktori output baru per pass. Request jaringan yang gagal bisa
jadi navigasi yang dibatalkan. Periksa penyebabnya sebelum mengubah kode game. Log dan gambar browser bisa
berisi data game privat. Simpan secara lokal.
