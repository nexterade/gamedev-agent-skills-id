---
name: game-docs
description: >
  Writes and maintains a game's design docs: a one-page GDD with a feature index and short feature
  notes, kept true to the code by a link and status checker. Use for "draft a GDD", "spec out this
  mechanic", or updating docs after a playtest or code change. Not for building a game when no
  docs were asked for (`prototype-fast`, `game-jam`), READMEs or level layouts (`level-design`).
---

# Game docs

Simpan desain game dalam kata sesedikit mungkin yang bakal tetap benar. GDD itu satu halaman yang
bilang game-nya apa dan metain fiturnya; detail tiap fitur ada di catatan pendeknya sendiri; dan tiap
angka di docs cocok sama kodenya. Docs yang nggak ada yang update itu lebih parah daripada nggak ada,
jadi tulis sedikit, edit di tempat, dan sinkronin tiap ada perubahan.

## Kapan dipakai

Jalanin cuma kalau user minta dokumen desain game, atau proyeknya udah punya GDD dan ada fitur yang
lagi dirancang, diubah, dibangun, atau dipotong. Minta dibikinin game atau fitur itu bukan minta
docs: biarin skill engine dan genre yang bangun (lewat `$router`), terus tawarin docs dalam satu
baris di akhir. Layout level ke `$level-design`. README, docs API, dan komentar kode bukan tugas
skill ini.

## Alur kerja

1. **Lihat dulu sebelum nulis.**
   - Cari docs yang udah ada: `GDD.md`, `*design*`, `*spec*`, `docs/`, `design/`, folder wiki,
     `specs/` (GitHub spec-kit), atau `.kiro/specs/` (Kiro). Pertahankan folder, nama file, bahasa,
     dan formatnya.
   - Baca percakapannya (chat perencanaan itu sumber utama) dan, kalau kodenya ada, repo serta
     `git diff`/`git log`. Jangan pernah nanya hal yang udah dijawab repo atau chat.
   - Golongin proyeknya ke salah satu dari tiga kasus. Ini nentuin semua langkah di bawah:
     - **Belum ada GDD.** GDD cuma dimulai kalau diminta.
     - **GDD dengan layout ini** (indeks fitur plus `features/<slug>/design.md`). Pakai mode apa adanya.
     - **GDD dalam bentuk lain** (satu file panjang, halaman wiki, folder spec tool). **Edit di
       tempat, dengan formatnya sendiri.** Bikin edit sekecil mungkin, ikutin gaya user. Jangan
       tambahin indeks, folder, atau header, dan jangan nyaranin restrukturisasi kecuali diminta
       (mode E).
2. **Pilih mode** dan baca bagiannya di [references/workflow-modes.md](references/workflow-modes.md):

   | User mau | Mode |
   |---|---|
   | GDD, dan belum ada | **A. Draft the GDD** |
   | fitur baru ditulisin | **B. New feature** |
   | fitur diubah setelah playtest, tuning, rework, atau dipotong | **C. Change a feature** |
   | docs dicocokin sama kode yang baru ditulis atau diubah | **D. Sync after coding** |
   | GDD lama dipecah ke layout ini (diminta jelas) | **E. Migrate** |
   | keputusan desain dicatat | **F. Record a decision** (juga ada di semua mode lain) |

3. **Tulis.** Pakai template buat dokumen yang dibikin, dan
   [references/doc-rules.md](references/doc-rules.md) buat tahu tiap fakta ditaruh di mana, baris
   keputusan, dan anotasi bukti. Ubah docs yang ada dengan edit kecil di bagian terkait; jangan
   generate ulang seluruh dokumen, karena pilihan kata user itu bagian dari desain.
4. **Verify.** Jalanin checker di folder docs (path relatif ke folder skill ini; pakai `python` kalau
   `python3` nggak ada):
   ```bash
   python3 scripts/check_docs.py <project>/docs
   python3 scripts/check_docs.py <project>/design --gdd game-design.md   # GDD under another name
   ```
   Exit 0: nggak ada error. Exit 1: benerin tiap `ERROR`, dan tiap `WARNING` yang memang nyata;
   jelasin kenapa sisanya nggak berlaku. Exit 2: folder atau nama `--gdd` salah. `NOTE gdd-no-index`
   artinya GDD-nya nggak pakai layout ini; itu nggak masalah, biarin strukturnya. Habis itu baca ulang
   tiap angka yang kamu sentuh dan cocokin ke sumbernya (kode, diff, atau pesan user).
5. **Serah terima** dalam beberapa baris: docs yang dibuat atau diubah (berupa link, atau diff buat
   edit kecil), isinya dalam 2 sampai 4 baris, `[ASSUMPTION]` dan pertanyaan yang beneran penting,
   serta keputusan yang dicatat atau status yang berubah. Tambahin langkah berikutnya cuma kalau nggak
   jelas. Jangan kasih to-do atau nawarin docs tambahan kecuali diminta. Jangan commit kecuali
   diminta.

## Apa yang ditulis, dan kapan

| Momen | Tulis |
|---|---|
| User minta GDD | `GDD.md` dari template, sekitar satu halaman, berisi desain aslinya, plus `design.md` berisi usulan awal yang konkret (aturan dan angka awal, ditandai `[ASSUMPTION]`) buat 2 atau 3 fitur yang dibutuhin core loop. Fitur lain cukup baris indeks berstatus `idea` |
| Satu fitur dirancang | `features/<slug>/design.md`-nya |
| Fitur mulai punya kode (status `in progress`) | `implementation.md` dan `testing.md`-nya, pendek, ditulis berdasarkan kode asli |
| Muncul kode yang dipakai bareng beberapa fitur (format save, event bus, alur scene) | `ARCHITECTURE.md`. Sebelum itu, cukup satu baris di ringkasan GDD yang nyebut engine |

Tulis lebih banyak cuma kalau user minta. Rencana buat kode yang belum ada bakal basi sebelum engine
dipilih, jadi nggak ditulis secara default.

**Status**, katanya sama di mana aja: `idea` → `designed` → `in progress` (kode udah mulai) →
`implemented`, plus `changed — code pending` dan `cut`. Status fitur ada di dua tempat, indeks GDD dan
header `**Status:**` di `design.md`, dan dua-duanya harus sama.

**Pertanyaan.** Maksimal satu ronde pendek sebelum draft pertama, dan nggak usah nanya kalau user
bilang "draft aja" atau udah ngasih jawabannya. Tanya cuma yang nggak boleh ditebak: core fantasy
(apa yang player lakuin dan rasain), audiens, dan platform, plus hal yang bikin draft mentok. Nomorin
pertanyaannya, kasih tiap pertanyaan 2 sampai 4 opsi dengan rekomendasimu di urutan pertama, dan
bilang jawaban singkat boleh ("1b, 2: PC aja"). Isi celah lain pakai default yang masuk akal bertanda
`[ASSUMPTION]` dan daftarin pertanyaan terbukanya pas serah terima, di mana ngejawabnya nggak bikin
user rugi apa-apa.

## Gotchas

- **"Draft GDD" ngasilin 20+ file.** Nulis catatan desain, rencana implementasi, dan rencana tes buat
  tiap fitur MVP, plus ARCHITECTURE.md, sebelum ada kode. Ikutin tabel di atas: satu halaman GDD plus
  catatan buat fitur core loop aja.
- **GDD-nya balik sebagai template kosong.** Pilar dan daftar fitur yang semua aturannya ditunda nggak
  ngasih user apa-apa buat dibangun atau didebat. Usulin mekanik inti dengan angka awal, tandain
  `[ASSUMPTION]`, biarin user ngubah.
- **Tambahan yang nggak diminta.** To-do ditulis ke GDD user, tawaran restrukturisasi, kalimat "mau
  aku tulisin docs lagi?". Edit yang diminta aja; taruh pertanyaan yang beneran terbuka di balasan.
- **GDD polos malah direstrukturisasi.** User minta "update dash di GDD kita" dan agent nambahin
  indeks fitur atau folder, sering cuma buat ngilangin pesan checker. Edit GDD di tempatnya;
  `gdd-no-index` dari checker cuma catatan.
- **"Catat keputusan ini" malah bikin satu set docs.** Kalau belum ada GDD, taruh keputusannya di
  tempat proyek biasa nyimpen catatan; mode F ngasih tahu di mana.
- **Nanya angka yang udah ada di kode.** Hasil tuning playtest sering masuk kode duluan. Di mode C dan
  D, baca diff dulu, dan set `changed — code pending` cuma kalau kodenya beneran belum berubah.
- **Agent mandek di pertanyaan.** Wawancara tiga ronde, atau berhenti buat nanya "docs-nya ditaruh di
  mana?". Pakai `docs/` (atau folder yang ada), sebut pas serah terima, dan maksimal satu ronde.
- **Kriteria dicentang padahal tesnya nggak ngebuktiin.** Yang dipercaya nama tesnya, bukan
  assertion-nya. Baca isi tes dan centang cuma bagian yang terbukti
  ([proof annotations](references/doc-rules.md#proof-annotations)).
- **Dua dokumen beda angka.** Angkanya disalin. Tiap fakta punya satu rumah; yang lain nge-link ke
  sana.
- **Docs fitur di samping spec tool.** Kalau proyek pakai spec-kit (`specs/NNN-name/spec.md`) atau
  spec Kiro (`.kiro/specs/<name>/`), itulah docs fiturnya. Link dari indeks GDD, jangan bikin salinan
  di `features/`.
- **Link putus setelah rename.** Slug nggak pernah berubah setelah dibuat; ganti judul fiturnya, bukan
  foldernya.
- **Konten hilang pas migrasi.** Mode E mindahin teks hampir persis dan ngecek pakai
  `--old <copy> --max-issues 0`, jadi nggak ada baris yang disembunyiin.

## Resources

- [references/workflow-modes.md](references/workflow-modes.md): langkah buat mode A sampai F. Baca
  bagian mode yang dipilih aja.
- [references/doc-rules.md](references/doc-rules.md): satu fakta satu rumah; apa yang dihitung fitur;
  baris keputusan; anotasi bukti; jebakan testing; aturan penulisan. Baca sebelum nulis atau sinkron
  docs.
- [references/gdd-template.md](references/gdd-template.md): baca pas nyusun GDD (mode A) atau migrasi
  (mode E).
- [references/feature-templates.md](references/feature-templates.md): baca pas bikin `design.md`,
  `implementation.md`, atau `testing.md` fitur.
- [references/architecture-template.md](references/architecture-template.md): baca pas kode bersama
  pertama kali butuh ARCHITECTURE.md.
- `scripts/check_docs.py`: checker read-only (langkah 4). `--help` nampilin opsi dan semua kode issue.

## Related skills

- `$router`: milih skill engine dan genre yang ngebangun isi docs.
- `$prototype-fast`: nyari tahu apakah satu mekanik seru; tulis catatan fiturnya setelah dipertahankan.
- `$game-jam`: nentuin scope di bawah deadline. Docs jam cukup halaman GDD aja.
- `$level-design`: layout, pacing, dan encounter per level.
