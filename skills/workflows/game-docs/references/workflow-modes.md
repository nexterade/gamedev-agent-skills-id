# Mode alur kerja

Langkah untuk tiap mode di alur kerja SKILL.md. Baca cuma bagian yang kamu butuhkan. "Folder docs" artinya folder yang udah dipakai proyek, atau `docs/` kalau belum ada. Tempat tiap fakta, baris keputusan, dan aturan bukti ada di `references/doc-rules.md`. Aturan bertanya dan tabel "apa yang ditulis, dan kapan" ada di SKILL.md.

**GDD yang nggak pakai layout ini** (satu file panjang, halaman wiki): jalankan mode B, C, D, dan F terhadap section milik GDD itu, dengan formatnya sendiri. Bikin edit sekecil mungkin yang menjaga dokumen tetap benar, dengan gaya user: ubah baris yang memuat nilai lama dan, kalau dokumennya punya catatan atau change log, tulis lama → baru di sana. Jangan bikin index, folder, atau header, dan jangan sarankan restrukturisasi kecuali user minta.

- [Mode A: Susun draft GDD](#mode-a-susun-draft-gdd)
- [Mode B: Fitur baru](#mode-b-fitur-baru)
- [Mode C: Ubah fitur](#mode-c-ubah-fitur)
- [Mode D: Sinkron setelah coding](#mode-d-sinkron-setelah-coding)
- [Mode E: Migrasi dokumen yang ada](#mode-e-migrasi-dokumen-yang-ada)
- [Mode F: Catat keputusan](#mode-f-catat-keputusan)

## Mode A: Susun draft GDD

1. **Kumpulkan.** Ambil semua jawaban yang bisa dari pitch, chat perencanaan, dan repo. Lalu ajukan satu ronde pertanyaan yang diizinkan SKILL.md, atau nggak sama sekali.
2. **Potong game jadi fitur-fitur.** Daftarkan fitur MVP (biasanya 4 sampai 10) dan yang kemungkinan menyusul sebagai baris di index GDD. Namai masing-masing dengan slug kata benda pendek (`combo`, `day-night`); slug nggak pernah berubah begitu foldernya ada.
3. **Tulis `GDD.md`** dari `references/gdd-template.md` di folder docs. Incar satu halaman, sekitar 100 baris: kalau sebuah section tumbuh lebih dari satu layar, detailnya pantas masuk catatan fitur. Summary, pillar, dan core loop harus menyatakan desain yang sebenarnya dengan kata konkret (apa yang player keluarkan, lakukan, pertaruhkan, dan menangkan), bukan placeholder.
4. **Desain intinya; jangan balikin template kosong.** Draft yang bisa direspons user lebih berguna daripada formulir kosong. Untuk 2 atau 3 fitur yang dibutuhkan core loop (yang dibangun di milestone 1), tulis `features/<slug>/design.md` dari `references/feature-templates.md` dengan usulan pertama yang konkret: aturan, angka awal, bagaimana pertarungan atau level dimenangkan dan dikalahkan. Tandai tiap nilai yang nggak dikasih user dengan `[ASSUMPTION]` supaya bisa diubah. Set baris itu ke `designed`. Baris lain tetap `idea`, dengan ringkasan satu baris dan tanpa folder.
   - **Game-nya udah punya kode:** fitur yang udah dibangun dapat status `implemented` dan catatan yang angkanya dibaca dari kode. Jangan tulis `implementation.md` atau `testing.md`-nya di putaran ini; tawarkan sebagai langkah berikutnya. Warning `feature-doc-missing` dari checker untuk fitur itu memang wajar pada titik ini, dan sebutkan di serah terima.
5. **Verifikasi dan serahkan.** Sebutkan nilai mana yang asumsi, dan sebut satu langkah berikutnya cuma kalau nggak jelas (biasanya prototype core loop dengan `$prototype-fast`). Jangan mulai ngoding di turn yang sama kecuali user minta.

## Mode B: Fitur baru

1. Baca GDD (pillar, core loop, feature index) dan catatan fitur yang disentuh fitur ini. Kalau fiturnya melawan sebuah pillar, bilang terus terang; apa pun keputusannya, catat.
2. Kalau idenya masih kasar, ajukan satu ronde pendek soal yang kurang: tujuan dari sisi player, interaksi dengan sistem yang ada, angka, kasus gagal dan edge case. Tawarkan opsi plus rekomendasi, bukan pertanyaan terbuka.
3. Tulis `features/<slug>/design.md`. Tambahkan baris index (status `designed`) dan satu baris change log.
4. Kalau kodenya udah ada, atau user minta, tulis juga `implementation.md` dan `testing.md` berdasarkan kode asli (mode D, langkah 2 dan 3).

## Mode C: Ubah fitur

1. **Cari dulu nilai barunya.** Cek `git diff`, `git log -p` di file config atau tuning, dan percakapan. Tuning hasil playtest sering masuk ke kode sebelum dokumen, dan angka yang ada di diff bukan pertanyaan buat user.
2. **Edit `design.md` di tempat** supaya menggambarkan desain sekarang, bukan sejarahnya. Tambahkan baris History bertanggal dengan nilai lama, nilai baru, dan alasannya ("2026-11-02: cap multiplier ×5 → ×6 setelah playtest, D-014"). Catatan playtest layak ada di sini: apa yang terlihat dan apa yang diubah. Jangan tulis to-do atau tindak lanjut ke dokumen user kecuali diminta; taruh pertanyaan terbuka di balasanmu saja.
3. **Tuntaskan.** Kalau kodenya udah memuat perubahan itu, update angka di `implementation.md` dan `testing.md` (kalau ada). Kalau kodenya belum memuatnya, set `changed — code pending` di `design.md` dan index GDD. Cek catatan fitur lain yang nge-link ke sini.
4. **Catat keputusan** (mode F) kalau perubahannya membalik pilihan sebelumnya atau memilih di antara alternatif yang nyata.
5. **Memotong fitur:** set status ke `cut`, pertahankan foldernya, dan tambahkan catatan pendek di atas `design.md` soal alasannya. Ide yang dipotong suka balik lagi, dan alasannya itu bagian yang berharga.

## Mode D: Sinkron setelah coding

Tujuannya: orang yang baca dokumen besok bisa percaya dokumen itu menggambarkan kode apa adanya.

1. **Cari apa yang berubah:** `git diff`, atau `git log` sejak dokumen terakhir disentuh (`git log -1 --format=%cs -- <docs>/features/<slug>`), atau pekerjaan yang dilakukan di percakapan ini.
2. **Baca kodenya**, bukan rencana atau ingatanmu. Saat sebuah fitur pertama kali punya kode, set ke `in progress` dan buat `implementation.md`-nya dari template, singkat: path file asli, nama konstanta config, event, data save. Apa pun yang dibangun beda dari `design.md` masuk ke Deviations; lalu update `design.md` (dan catat) atau laporkan sebagai bug.
3. **Update `testing.md`** (buat bareng `implementation.md`). Centang kriteria cuma kalau ada tes bernama atau cek manual bertanggal yang membuktikannya, dengan buktinya di sebelahnya (proof annotations di `references/doc-rules.md`). Jalankan tesnya kalau bisa dan laporkan hasil sebenarnya.
4. **Set status** (`in progress` → `implemented` kalau fiturnya jalan dari ujung ke ujung) di `design.md` dan index GDD, lalu tambahkan baris History yang menyebut commit-nya kalau ada.
5. **Struktur bersama:** saat kode yang jadi tumpuan beberapa fitur muncul atau berubah (versi save, event, alur scene, pindah folder), tulis atau update `ARCHITECTURE.md` dari `references/architecture-template.md`.

## Mode E: Migrasi dokumen yang ada

Cuma kalau user memintanya. Memindahkan konten nggak boleh menghilangkan apa pun: rencanakan, pindahkan, lalu cek.

1. Baca dokumen lama sampai habis: GDD dan semua file sampingan (proposal, catatan desain, review).
2. Simpan salinan GDD lama **di luar** folder docs untuk checker, misalnya `git show HEAD:docs/GDD.md > <scratch>/old-GDD.md`, atau salinan biasa yang dibuat sebelum mulai.
3. Bikin **tabel pemetaan**: tiap section atau file sampingan lama → rumah barunya (GDD atau `features/<slug>/design|implementation|testing`). Pecah section campuran: aturan ke `design.md`, catatan teknis ke `implementation.md`, acceptance criteria ke `testing.md`. Sebuah fitur dapat `implementation.md` atau `testing.md` cuma kalau dokumen lama punya konten itu atau kodenya ada. Tunjukkan pemetaannya dan dapatkan satu "ya" sebelum memindahkan apa pun; di titik ini kesalahan masih murah.
4. Pindahkan teks **nyaris kata per kata**. Perbaiki cuma yang dipaksa lokasi baru: heading, link, dan rujukan "see §6.10", yang jadi link. Angka, tabel, dan centang dipertahankan persis.
5. Simpan riwayatnya: change log lama tetap di GDD. Gabungkan dokumen sampingan bertanggal ke fiturnya, pindahkan aslinya ke `archive/` di folder docs, dan link dari History fitur itu. Checker mengabaikan `archive/` saat membandingkan.
6. Jalankan `python3 scripts/check_docs.py <docs> --old <scratch>/old-GDD.md --max-issues 0` (ulangi `--old` untuk tiap file sampingan). Untuk tiap baris dan angka yang dilaporkan, entah kontennya udah mendarat dalam susunan kata lain (aman) atau hilang (kembalikan).
7. Tambahkan baris change log: "Docs split into GDD + features/".

## Mode F: Catat keputusan

Catat keputusan kalau nanti bakal penting: memilih di antara alternatif nyata, membalik pilihan sebelumnya, atau bakal ada yang nanya "kenapa begini?". Lewati hal remeh.

- **GDD dengan layout ini:** tambahkan baris ke GDD §Decisions (baris keputusan di `references/doc-rules.md`). Catatan fitur menyebut ID-nya di baris History; jangan salin alasannya.
- **GDD dalam bentuk lain:** tambahkan ke section keputusan atau change log milik GDD itu; kalau nggak punya dua-duanya, tambahkan tabel "Decisions" pendek di akhir dan sebutkan di serah terima.
- **Nggak ada GDD:** tambahkan di tempat proyek menyimpan keputusan atau catatan (`docs/adr/`, `decisions.md`, `NOTES.md`). Kalau nggak ada tempat begitu, buat `docs/decisions.md` yang isinya cuma tabel keputusan dan baris ini. Jangan mulai GDD; tawarkan satu dalam satu baris. Checker butuh GDD, jadi lewati di sini dan baca ulang barisnya sebagai gantinya.
