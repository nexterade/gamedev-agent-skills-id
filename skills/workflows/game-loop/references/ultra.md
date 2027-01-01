# Ultra — run kreatif panjang

Pakai cuma kalau user memilih Ultra atau secara eksplisit minta kerja berkelanjutan tanpa batas yang
ditentukan. Jalankan di dalam host yang aktif. **Plafon** dua hari artinya kamu dapat maksimal dua hari.
Selesai lebih cepat kalau pekerjaannya tuntas. Pertahankan waktu mulai dan deadline asli melewati jeda. Di
tiap checkpoint, cek waktu nyata, perubahan dari user, dan usage yang tersedia. Sisakan ruang buat packaging
dan cold start terakhir. Kalau user memulai mode long-run milik host seperti `/goal` atau Persistent mode,
kerja di dalamnya. Jangan bikin scheduler, job berbayar, atau model luar sendiri buat memperpanjang run.

## Pilih arah yang layak dikejar

Dengan kendali kreatif, coba beberapa konsep yang berbeda di catatan kerja. Untuk masing-masing, bayangkan
momen sepuluh detik yang bisa dimainkan, keputusan yang bisa membalik run yang hampir kalah, dan gambar yang
membekas. Pilih yang interaksi tersulit dan janji visualnya bisa kamu wujudkan di target. Gabungkan ide cuma
kalau itu memperdalam aksi yang sama. Jaga tujuan pertama pemain tetap jelas.

Contoh: brief-nya "taman mungil, cuaca raksasa." Kandidatnya menangkap embun sebelum matahari terbit, melipat
daun jadi tempat berteduh, dan mengarahkan benih di hembusan angin. Pilih mengarahkan kalau momen yang
memuaskan itu membaca angin dan melengkungkan benih ke bunga yang bergerak. Toko bisa menunggu. Yang penting
sekarang: hembusan yang kelihatan dan nyaris-kena yang dipahami pemain.

## Kerja dalam milestone yang bisa dimainkan

Pakai baris yang cocok dengan risiko terbesar yang tersisa. Pertahankan build dari mulai sampai tamat di tiap
milestone. Balik ke baris sebelumnya kalau perubahan belakangan merusaknya.

| Fokus | Coba | Keputusan |
|---|---|---|
| Interaksi khas | Bandingkan dua kontrol atau dua kurva timing di course pendek yang sama. | Pertahankan yang membiarkan pemain memperbaiki kesalahan dan tetap menghargai kemahiran. |
| Arah visual | Bandingkan dua capture gameplay asli dengan kamera yang sama. Coba rentang value, setup cahaya, siluet, atau komposisi berbeda. | Pilih gambar yang lebih kuat **saat bergerak** dan tetap bikin aksi berikutnya terbaca. Bawa palet dan bentuknya ke seluruh game. |
| Kedalaman | Kasih kegunaan kedua ke aksi yang udah ada. Desain pengenalan, twist, dan payoff. | Kalau input yang sama menang di semua situasi, ubah keputusannya sebelum menambah level. |
| Kesulitan | Coba rute biasa, kesalahan sengaja, dan shortcut jago. Simpan satu seed atau stage untuk cek buta. | Buang kegagalan yang nggak bisa dihindari. Pertahankan tegangan yang adil dan balik main dengan cepat. |
| Detail sensorik | Bandingkan gerakan dan suara di momen sebuah aksi berefek. Periksa scene ramai dan sepi. | Pertahankan feedback yang membawa informasi. Jaga reduced motion, mute, dan keterbacaan. |
| Ketahanan | Jalankan sesi berturut-turut, pause dan resume, ganti fokus, resize, coba sesi panjang, dan ukur biaya frame di device yang ada. | Selidiki jumlah yang terus naik atau hitch sebelum menambah efek. Catat batas device. |
| Pengiriman | Jalankan distributable tanpa editor, save developer, atau state server sementara. | Tutup celah packaging sebelum menyebutnya selesai. |

## Review dengan mata segar

Di sebuah milestone, kesampingkan solusi yang kamu maksud. Lihat cuma brief, hasil yang bisa dimainkan, trace
input, capture, dan error. Tulis kritik terkuat yang bisa kamu dukung, termasuk di bagian permainan mana itu
terjadi. Coba reproduksi. Kalau perubahan terakhir cuma memindahkan masalahnya, pulihkan versi yang lebih
baik dan ganti pendekatan. Hindari skor kualitas karangan. Kalau host-mu bisa memulai subagent, kasih cuma
brief dan build-nya, lalu minta ia main dan menulis kritik terkuat.

Di host yang bisa memahami video dan audio, tonton run pendek yang sebanding di kecepatan normal, lalu
periksa momen yang susah dibaca frame per frame. Misalnya, ukur dari peringatan pertama yang kelihatan sampai
momen terakhir pemain masih bisa menghindari rintangan. Bandingkan jendela itu dengan waktu gerak sebenarnya.
Wind-up yang lebih panjang bisa lebih membantu daripada efek yang lebih terang.

## Berhenti dan lanjutkan

Di tiap milestone, ingat lokasi build terbaik, fitur yang dijanjikan, rute yang terbukti, ide yang ditolak,
dan risiko tersisa. Simpan salinan yang jalan di tempat aman. Pertahankan jurnal milik checkpoint helper
supaya sesi yang dilanjutkan tahu pass yang terpakai dan deadline. Untuk game satu file, ia juga bisa
menyimpan snapshot. Di sesi lanjutan, mainkan ulang rute yang terbukti dan cek deadline **sebelum** mencoba
lebih banyak.

Berhenti begitu scope yang diminta jalan, cek akhir lolos, dan review segar cuma menemukan perubahan kosmetik
tersisa. Berhenti juga kalau ada batas eksplisit, pembatalan, atau blocker setelah semua pekerjaan mandiri
yang berguna habis. Kalau dua pass gagal, ganti pendekatan. Kalau pendekatan berbeda juga gagal, lindungi
build terbaik dan pindah ke kelemahan teramati yang lain. Hindari bolak-balik di antara versi yang sama
bagusnya.

Skill nggak bisa menjaga app yang udah dimatikan tetap hidup atau memberi usage tambahan. Kalau terputus,
bikin supaya bisa dilanjutkan dengan "Resume Game Loop from [journal path]" tanpa mengulang intake.
