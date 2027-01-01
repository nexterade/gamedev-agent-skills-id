---
name: web-game-playtest
description: >
  Playtests a browser game through real inputs and verifies the result with screenshots,
  game state and browser errors. Use for a playable web build, a canvas smoke test, an
  automated game replay or checking a mobile tap, score or restart in Playwright. Not for
  building a whole game (game-loop), ordinary website QA or fixing Phaser physics
  (phaser-arcade-physics).
---

# Browser game playtesting

Buktikan satu perjalanan singkat pemain di build yang lagi jalan. Pakai tes browser yang udah ada di
proyek, browser driver yang tersedia, atau runner lokal bawaan. Isolasi data tes dan save.

## Alur kerja

1. Cari command buat launch, kontrol yang asli, state awal, dan hasil yang diharapkan. Jalankan build
   dan tes logika yang relevan. Buka game HTML lokal yang self-contained secara offline, atau start
   server lokal tepercaya yang di-bind ke loopback. Catat target dan viewport. Pakai browser context
   baru tanpa login pribadi.
2. Pilih **sebelum → input → sesudah** yang bisa diamati. Contoh: skor terbaca 0, gerak kanan ke
   pickup, skor jadi 1. Sertakan rute gagal atau alternatif, lalu restart di tab yang sama. Cek satu
   aksi tetap dihitung sekali. Coba tahan tombol aktivasi di button yang lagi fokus. Key repeat native
   bisa menghasilkan beberapa klik.
3. Tunggu kontrol interaktif atau state gameplay. Kirim tombol, klik, tap, atau drag yang asli. Elemen
   canvas saja bisa muncul sebelum loader atau physics world siap. Jangan pernah memutasi state yang
   lagi dites supaya lolos.
4. Capture pembukaan, permainan aktif, dan hasil akhir. Periksa **seluruh viewport** buat cari kontrol
   yang menutupi player, renderer kosong, teks terpotong, dan layout yang loncat. Di laptop pendek
   (misalnya 1024 × 600) dan HP di kedua orientasi, cek pemain bisa baca petunjuk dan menjangkau
   kontrol. Emulasi sentuh nggak bisa mengukur kecepatan GPU HP.
5. Baca page exception, error console, request gagal, dan kegagalan HTTP. Pastikan perubahan state dan
   screenshot sejalan. Laporkan langkah reproduksi dan bukti nyata. Kalau diminta benerin masalah,
   ulang rute yang sama di build yang udah diubah, lalu rute baru.

## Local runner

Dari direktori tepercaya yang terpasang `playwright` atau `@playwright/test`, pakai path absolut
`scripts/playtest.mjs` milik skill ini. Pakai `--file` untuk file HTML standalone. Untuk URL, start
server dulu.
Kalau package-nya nggak ada, pakai browser tool yang tersedia atau environment tes terisolasi. Jangan
masukkan dependency tes ke bundle production game.

```bash
node scripts/playtest.mjs --file "My Game.html" --plan pickup.json --out offline-01
node scripts/playtest.mjs http://127.0.0.1:5173 --plan pickup.json --out run-01
```

Contoh `pickup.json` untuk game dengan skor HTML dan kontrol restart. Sesuaikan selector, nilai, dan
tombol dengan game aslinya. Tiap direktori output harus baru.

```json
{
  "viewport": [1280, 720],
  "steps": [
    {"click": "#start"},
    {"expectText": ["#score", "0"]},
    {"capture": "ready"},
    {"down": "ArrowRight"},
    {"expectText": ["#score", "1"]},
    {"up": "ArrowRight"},
    {"capture": "pickup"},
    {"click": "#retry"},
    {"expectText": ["#score", "0"]},
    {"capture": "reset"}
  ]
}
```

Untuk koordinat canvas, gesture kontinu, state hook, atau CI, baca
[browser plans](references/browser-plans.md). Tambahkan `--video` buat memeriksa pergerakan di antara
capture dalam WebM tanpa suara. Pakai tes proyek untuk multitouch, iframe, atau pointer lock.

## Verify

Exit 0 artinya plan selesai tanpa error browser yang tertangkap, 1 artinya kegagalan browser atau tes,
2 artinya error setup atau plan. Baca `report.json` dan buka PNG-nya sekalipun sukses. Ulang sebuah
rute dengan `plan.json` yang tersimpan di direktori baru. Report mencatat versi browser dan target,
tanpa query dan fragment URL. Mode offline juga mencatat SHA-256 file HTML dan menandai request ke file
lokal lain. Pakai server loopback untuk build multi-file. Jaga data game, plan, log, dan rekaman tetap
privat. Periksa sendiri pixel-nya. Kalau gagal, cek `failedStep` dan `_failure.png` kalau ada.
Berikan path bukti, keterbatasan, dan interaksi pertama yang gagal. Stop cuma server lokal yang kamu
start sendiri.

## Gotchas

- **Tes lolos tanpa gerak** → ia meng-assert nilai yang dari awal udah benar. Tetapkan state awal, picu
  hasil yang berbeda, dan tes kebalikannya saat restart.
- **Tap meleset di DPI tinggi** → pakai rectangle canvas yang tampil di layar. Drawing buffer-nya bisa
  jauh lebih besar. Hindari koordinat layar yang terikat ke satu viewport.
- **Tombol ditahan nggak ngefek** → cek fokus, overlay, dan state pause. Pakai `down` melewati transisi
  state dan `up` setelahnya. Satu `press` bisa jatuh di antara tick update.
- **Semua tes menyimpan frame hitam** → pastikan renderer dan context, periksa error halaman, dan
  bandingkan dengan run headed kalau ada. Assertion JS yang sukses nggak membuktikan rendering.
- **Halaman lokal memuat konten remote** → tes file standalone di mode offline buat mendeteksi
  ketergantungan jaringan. Di mode server, cuma URL awal yang dibatasi ke loopback. Dua mode itu bukan
  sandbox. Pakai build tepercaya.

## Version notes

Terakhir diverifikasi 2026-12-14 dengan Node.js 24 dan Playwright 1.66. Runner butuh Node 22+, salah
satu package tersebut, dan browser Chromium-nya atau Chrome atau Edge yang terpasang.
[Playwright input](https://playwright.dev/docs/input) ·
[Video](https://playwright.dev/docs/videos) ·
[Locators](https://playwright.dev/docs/locators) ·
[Browser contexts](https://playwright.dev/docs/browser-contexts)
