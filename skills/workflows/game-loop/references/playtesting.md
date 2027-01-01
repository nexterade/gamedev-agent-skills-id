# Mainkan game yang kamu buat

Pilih rute yang cocok dengan tool yang tersedia. Pakai command, aset, kontrol, dan versi proyek yang asli.
Jangan pernah arahkan tes ke save production, pembelian sungguhan, atau akun asli.

## Bangun rute yang bisa diulang

Rekam trace pendek dengan seed atau fixture save, device, dan timing input. Tes jalur input asli dan aturan
game deterministik kalau memungkinkan. Simulasi yang langsung memanggil `collect()` bisa mengetes skor tapi
nggak bisa menunjukkan pickup-nya bisa dijangkau.

| Pengalaman pemain | Probe | Yang dibandingkan |
|---|---|---|
| Platforming | Lompat kecepetan, di tepi, telat satu beat, dan saat mendarat. Tahan sampai mendarat. | Posisi di frame pertama yang diterima, pengulangan nggak sengaja, zona pendaratan yang terbaca |
| Puzzle atau taktik | Selesaikan papan yang dikenal, ambil langkah salah, undo, lalu coba seed lain. | Pilihan legal, bisa dibalik, tujuan terjangkau, nggak ada jalan buntu paksa tanpa reset |
| Eksplorasi atau 3D | Dekati dari dua sisi, masuk pojok, berbelok, pause dan resume. | Oklusi kamera, serah terima kontrol, petunjuk terbaca sebelum percabangan |
| Builder atau simulator | Lakukan pembelian pertama, habiskan sampai nol, dan reload save lokal. | Waktu tanpa pilihan, pemulihan tanpa pembelian, nggak ada hadiah dobel |
| Endless atau arcade | Coba main pasif, rute berisiko, dan run biasa. Restart setelah kalah. | Apakah taktik yang sama selalu menang, waktu peringatan, reset skor dan pemulihan |
| Rhythm atau action | Bandingkan rekaman input, frame respons, dan suara. Tes dalam keadaan mute. | Apakah feedback jatuh pas di event-nya? Bisakah pemain bertindak tanpa mendengarnya? |

Untuk kesulitan, isolasi lonjakannya. Ulangi section dengan seed yang sama menggunakan input awal, normal,
dan telat. Hitung percobaan sebenarnya dan lokasi kegagalan pertama. Bandingkan satu perubahan di section
itu, lalu tes rute yang tadi kamu tahan. Tingkat sukses bot adalah bukti soal bot itu. Jangan sajikan
sebagai playtest manusia atau preferensi pemain yang terukur.

Kalau ada instruksi, benar-benar ikuti saat instruksinya muncul. Apakah langkah yang disarankan berhasil
kalau dua target berikutnya ada di sisi yang sama? Amati apa yang terjadi kalau pemain mengikuti petunjuk
pertama secara harfiah atau mencoba replay begitu tombolnya muncul.

### Coba ronde kedua yang canggung

Ambil input yang mengakhiri ronde sebelumnya dan coba terlalu cepat, agak telat, atau ditahan. Bisakah itu
melewati selebrasi, menghabiskan dua langkah, atau bertindak di layar berikutnya? Cek di mana fokus keyboard
mendarat. Coba restart dengan kontrol yang udah kamu pakai.

Untuk update, simpan salinan sekali pakai dari save lama. Buka build baru terhadapnya, dapatkan hasil yang
lebih buruk, tutup game-nya, dan buka lagi. Cek progres yang benar-benar tersimpan. Game HTML offline bisa
dapat storage baru di path file baru, bahkan di browser yang sama. Tes upgrade di path tes yang sama.
Jelaskan cara menjaga save asli sebelum mengganti file. Jangan pernah bereksperimen di satu-satunya salinan
milik pemain.

## Pilih cara menjalankan

| Proyek | Cek pertama yang berguna | Bukti lebih dari sekadar boot |
|---|---|---|
| Browser, Phaser, PixiJS, three.js | Browser driver ke server proyek lokal, atau runner `web-game-playtest` dengan `--file` untuk HTML standalone. | Kirim tombol, tap, atau drag kontinu. Cocokkan perubahan skor atau state dengan screenshot. Coba `--video` buat replay tanpa suara dari transisi yang rumit. |
| Godot | `godot --headless --path . --import` dan test runner proyek. | Baca stderr walaupun exit 0. Jalankan aksi lewat tick fisika. Capture renderer asli untuk visual. |
| Unity | Jalankan tes PlayMode proyek atau pakai editor yang terhubung. | Cek jumlah frame maju sebelum mengambil sampel gerakan. Periksa XML tes yang baru dan error console. |
| Unreal | Jalankan filter tes otomatis proyek dengan Editor yang cocok. | Pastikan jumlah tes bukan nol. Pakai Play In Editor yang ter-render atau run hasil package untuk kamera dan material. |
| Roblox | Pakai Studio Test atau koneksi Studio yang udah ada. | Coba UI client dan periksa state server. Pakai Server & Clients untuk hasil bersama. |
| Ebitengine | `go test ./...` kalau grafis tersedia. Starter bawaan mendukung `go run . -demo -shot run.png`. | Periksa capture dan tes kontrol asli setelah playback terscript. |
| Bevy | `cargo test` untuk schedule deterministik, lalu run target proyek. | Jalankan update app melewati transisi state, lalu periksa world yang ter-render. |
| pygame, LÖVE, Defold | Entry Python proyek, `love .`, atau build dan bundle Bob yang cocok. | Masukkan input asli dan wajibkan hasil akhir run. Display dummy dan bundle headless nggak bisa membuktikan kualitas visual. |

Utamakan script yang udah ada. Kalau tool-nya nggak ada, periksa dependency lokal proyek, pakai runtime lain
yang diizinkan, atau coba aturan secara terisolasi dulu. Jaga test hook tetap lokal di build tes. Editor yang
nggak ada itu alasan buat memberi catatan pada bukti, jangan pernah buat diam-diam ganti engine.

## Cari perubahan berikutnya yang paling kuat

Tinjau pembukaan, momen ramai, dan hasil akhir. Sembunyikan debug HUD. Amati kontras, framing kamera, suara
yang saling berebut, feedback visual yang telat, dan jalur balik ke permainan yang hilang. Periksa layar
laptop pendek dan HP yang dimiringkan kalau relevan. Canvas yang di-scale bisa pas sempurna tapi labelnya
jadi nggak terbaca. Cek langkah pertama tanpa scroll atau zoom. Uji kehilangan fokus, tombol ditahan, drag
yang terputus, atau controller kedua. Pilih masalah teramati yang paling berdampak untuk pass berikutnya.

Kalau ada tool audio atau video, bandingkan event pendek yang sama di build yang berdekatan. Di 60 fps,
delay tiga frame itu sekitar 50 ms. Pakai timestamp rekaman untuk video variable-rate. Rekaman layar memuat
latensi capture, jadi pakai timestamp game untuk pengukuran presisi. Tinjau output game saja dan hindari
merekam aplikasi lain, notifikasi, atau mikrofon.
