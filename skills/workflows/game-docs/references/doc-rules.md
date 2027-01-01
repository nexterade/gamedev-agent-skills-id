# Aturan dokumen

Di mana tiap fakta disimpan dan bagaimana dokumen ditulis. Baca ini sebelum nulis atau menyinkronkan dokumen apa pun.

## Satu fakta, satu rumah

Tiap fakta tinggal di satu tempat, dan yang lain nge-link ke situ. Angka tuning tinggal di `design.md` fiturnya; index GDD ngasih ringkasan satu baris plus link, `implementation.md` menyebut nama konstanta config yang memegang angkanya, dan `testing.md` mengetesnya. Kalau tergoda nyalin sesuatu, link saja.

| Jenis konten | Rumahnya |
|---|---|
| Pitch, audiens, platform, pillar, core loop, tone, *arahan* art dan audio | GDD |
| Aturan, angka, UX, feel, art atau audio yang *khusus satu fitur* | `features/<slug>/design.md` |
| File mana yang disentuh fitur, datanya, event, persistensi, penyimpangan | `features/<slug>/implementation.md` |
| Acceptance criteria dan buktinya, langkah playtest, metrik yang dipantau | `features/<slug>/testing.md` |
| Engine, alur scene, event bus, format save, konvensi config, perf budget | ARCHITECTURE (begitu kodenya ada) |
| Keputusan yang pengaruhnya lebih dari hari ini | GDD §Decisions |
| Apa berubah kapan | GDD §Change log, dan baris History tiap dokumen fitur |

## Apa yang dihitung sebagai fitur

Apa pun yang bisa didesain, dibangun, dikirim, dan dites sebagai satu unit: mekanik (combo, jump), sistem (save, kurva kesulitan), layar atau flow (garage, tutorial), set konten (biome, daftar kendaraan), atau urusan platform (kontrol, PWA). Arahan global (pillar, gaya art) bukan fitur. Slug berupa kata benda pendek kebab-case (`combo`, `day-night`, `first-run-tutorial`) dan nggak pernah diubah setelah dibuat, karena dokumen lain nge-link ke situ.

## Baris keputusan

| ID | Date | Decision | Alternatives considered | Why | Affects |
|---|---|---|---|---|---|
| D-014 | 2026-11-02 | Combo cap ×6 | keep ×5; uncapped | playtests: skilled runs flatline at ×5 by 2 km | combo (link relatif ke `features/combo/design.md`) |

ID jalan berurutan dan nggak pernah dipakai ulang. Keputusan yang digantikan tetap ada di tabel, dengan "→ superseded by D-021" ditambahkan ke sel Decision-nya. "Why" menyebut buktinya (playtest, pengukuran, batasan), supaya pembaca nanti bisa menilai apakah masih berlaku.

## Proof annotations

Tiap kriteria di `testing.md` diakhiri buktinya, atau alasan kenapa belum ada, dalam tanda kurung. Checker ngasih warning untuk baris yang dicentang tanpa `(…)`.

```text
- [x] Multiplier rises on each stunt  *(tests/combo.test.ts › stunts)*
- [x] Share card renders  *(browser check 2026-10-27: headless Chrome, 390×844 touch, Web Share API stubbed)*
- [ ] The iOS share sheet receives the card  *(not proven: needs a device)*
```

Kriteria milik fitur lain nggak dicentang di sini: tulis baris biasa "Covered in" yang nge-link ke `testing.md` fitur itu.

## Jebakan testing

Kotak tercentang yang nggak benar itu lebih parah daripada yang belum dicentang, karena nggak ada yang ngecek lagi.

- **Nama tes bukan bukti; assertion-nya yang jadi bukti.** Tes berjudul "oil locks lane changes for 0.8 s" bisa jadi cuma mengecek lajur tepat setelah genangan, dan unit test `Combo.update(held)` nggak membuktikan permainan asli mengoper `held`. Baca isi tesnya. Kalau buktinya mencakup kurang dari kriteria, pecah: centang bagian yang terbukti, ditulis sesempit tesnya, dan sisanya biarkan kosong dengan alasannya.
- **Tes baru yang nggak bisa gagal nggak membuktikan apa-apa.** Sebelum mencentang berdasarkan tes itu, rusak sebentar nilai yang dijaganya (angka config, flag data), lihat tesnya gagal, lalu kembalikan file-nya.
- **Cek browser dengan stub bukan berarti "jalan di device".** Sebutkan tanggal, browser, viewport, dan stub-nya di cek itu, dan sisakan baris terpisah yang belum dicentang untuk device asli.
- **Cek yang hasilnya mengejutkan dicurigai duluan.** Singkirkan dulu kemungkinan masalah di cek-nya sendiri (baca label setelah sudah di-reset) sebelum menyalahkan environment, lalu ambil error aslinya. Kode yang menelan error jadi fallback diam-diam menyembunyikan bug dengan cara ini.

## Aturan menulis

- **Angka untuk tiap tunable**, lengkap dengan satuan: kecepatan, timer, ukuran, HP, rate, harga. Tebakan awal boleh; tandai.
- **Acceptance criteria itu pernyataan yang bisa dicek** dengan angka atau hasil yang teramati ("kena hit menurunkan multiplier ke ×1 di frame yang sama"), bukan harapan ("combo terasa enak").
- **Panjang secukupnya.** Catatan fitur kecil bisa cuma 15 baris. Buang bagian yang nggak relevan; nggak usah isi "n/a".
- **Pertahankan bahasa** dokumen yang udah ada; dokumen baru pakai bahasa Inggris kecuali user minta lain. String dalam game tetap pakai bahasa game-nya.
- **Gampang di-skim lebih penting daripada lengkap.** Paragraf pendek, bullet, dan tabel; diagram atau tabel kalau bisa menggantikan satu paragraf.
