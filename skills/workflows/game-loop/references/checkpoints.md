# Jaga progres lintas interupsi

Pakai helper ini untuk Overdrive, Insane, dan Ultra, atau kalau run-nya mungkin berlangsung lebih lama dari
sesi ini. Ia menghitung pass, melacak deadline, dan bisa bikin snapshot game satu file. Butuh Python 3.10+
(`python3` kalau sesuai). Jalankan dari folder game dan panggil script-nya lewat path absolut; contoh di
sini menyingkatnya jadi `scripts/game_loop.py`.
`python scripts/game_loop.py --help` menjelaskan cek file, browser report, dan exit code.

## Mulai

Pilih folder privat baru di scratch space lokal yang persisten, di luar build, export, dan source control
game. Folder induknya harus udah ada. `start` menulis path absolut jurnal ke `.game-loop/journal` di folder
game, supaya chat baru bisa menemukannya. Folder itu mengabaikan dirinya sendiri di Git. Jangan ikutkan di
apa pun yang kamu kirim.

```bash
python scripts/game_loop.py start run-01 --effort arcade --brief "Lantern boat, phone. Spend light to see a shortcut. Reach the dock and replay." --evidence "Build A. Reached dock. Thumb hides channel marker at 390x844."
```

`--effort quick` mengizinkan 3 pass, `arcade` 8, `overdrive` 16, `insane` 32, dan `ultra` tanpa batas.
`--passes N` men-set batas eksplisit dari user. Untuk batas waktu, kasih sisa waktunya: `--hours 1.5` untuk
90 menit. Istirahat ikut dihitung, jadi cek deadline sebelum tiap pass.

Untuk game satu file, tambahkan `--artifact "game.html"` ke `start`, tiap `keep`, `discard`, dan `finish`,
serta `status` saat resume. `discard`, `finish`, dan `status` lalu menolak file yang beda dari build
terbaik. `--artifact` cuma menyimpan fingerprint. Tanpa `--snapshot`, simpan sendiri salinan build terbaik
supaya bisa dipulihkan. Untuk proyek yang lebih besar, taruh revisi dan path yang berubah di evidence dan
pakai backup milik proyek itu. Untuk pengiriman ZIP, fingerprint arsipnya dan mainkan salinan yang
diekstrak.

## Bandingkan

Catat satu pass setelah **tiap perubahan yang dites**. Pass yang dibuang tetap dihitung. Sebelum `discard`,
hapus cuma perubahanmu sendiri dan mainkan ulang build yang dipulihkan. Dengan `web-game-playtest`,
tambahkan `--web-report PATH/report.json` dari run baru yang lolos pada build yang kamu pertahankan.

```bash
python scripts/game_loop.py keep run-01 --change "Ring above the touch" --evidence "Build B. Ring visible in both lower corners. Dock reached." --next "Check the fork with an empty lantern."
python scripts/game_loop.py discard run-01 --change "Brighter river" --evidence "Hid the fork. Restored B and replayed both routes." --next "Rim the fork buoys."
python scripts/game_loop.py status run-01
```

## Pulihkan game satu file

Untuk run panjang pada game standalone kecil, tambahkan `--snapshot` ke `start` bareng `--artifact`. Tiap
build yang dipertahankan lalu disimpan utuh, tapi aset eksternal atau proyek engine nggak ikut. Kalau
sebuah pass merusak game, export build bagus terakhir ke **file baru**, bandingkan dengan pekerjaan
sekarang, pertahankan edit user yang lebih baru, dan tes lagi. `export` nggak memakan pass. `--pass N`
memilih pass 0 atau keep sebelumnya dari `status --history`.

```bash
python scripts/game_loop.py start run-02 --effort ultra --hours 48 --snapshot --artifact "game.html" --brief "One-file puzzle" --evidence "Solved board 1 by touch"
python scripts/game_loop.py export run-02 --out "recovered.html"
python scripts/game_loop.py discard run-02 --artifact "recovered.html" --change "Tighter stars" --evidence "Targets overlapped. Recovered build replayed" --next "Try outlines"
```

## Resume atau selesaikan

- Di chat baru, jalankan `status` dari folder game tanpa path jurnal. Ia membaca `.game-loop/journal`.
  Tambahkan `--artifact` untuk file yang di-fingerprint.
- `status` menampilkan brief, `passes` terpakai, `remaining`, pass terbaik (0 itu baseline), tes
  berikutnya, dan `phase`. Jangan pernah memulihkan menimpa pekerjaan yang lebih baru.
- `improve` artinya masih ada pass. `rethink` muncul setelah dua discard berturut-turut: pilih masalah lain
  atau sederhanakan. `review` artinya batas atau deadline tercapai: berhenti coba ide baru, cek build
  terbaik, dan serahkan. Cek akhir nggak memakan pass.
- Kalau user menambah pass setelah batas, atau cek akhir butuh perbaikan, mulai jurnal baru di folder baru
  dari build sekarang, dengan `--passes N`, `--hours` untuk sisa waktu, serta opsi `--artifact` dan
  `--snapshot` yang sama.
- Jalankan `finish` cuma setelah mengamati kelima cek pada build yang sama yang dikirim. Ia menutup jurnal
  sekalipun masih ada sisa pass. Kalau ada cek yang kurang, biarkan jurnal terbuka dan sebutkan yang mana.

```bash
python scripts/game_loop.py finish run-01 --play "Steered through the fork to the dock." --replay "Retried twice, light refilled." --presentation "Buoys clear at 390x844. Mute works." --challenge "Seed 37 without a shortcut." --health "Build and tests passed. No console errors."
```

Helper ini nggak pernah menjalankan model, memanggil layanan jaringan, atau membatalkan editanmu.
