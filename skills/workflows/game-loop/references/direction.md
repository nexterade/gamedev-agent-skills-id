# Memilih tool dan art

Mulai dari pengalaman yang mau user rasakan. Ini opsi saat arahnya masih terbuka. Proyek yang udah ada,
engine yang disebut, hardware target, dan syarat pengiriman didahulukan.

## Dari folder kosong

| Yang penting | Titik awal yang masuk akal | Risiko pertama yang dites |
|---|---|---|
| Dobel-klik satu file, bagikan game mungil | HTML inline, SVG atau Canvas, dan Web Audio | Buka offline, main tanpa server, unlock suara di interaksi pertama |
| Main di HP dan laptop | Web game responsif. Phaser untuk game 2D yang berat di scene atau fisika, PixiJS untuk rendering 2D custom | Area tap, sentuh vs scroll, orientasi, dan frame time di target terkecil |
| Link 3D yang bisa dibuka siapa pun | three.js dengan bundler proyek atau aset lokal | Kamera, kontrol, jatah loading, dan dukungan di device target |
| Proyek game 2D atau 3D yang bisa diedit | Engine yang tersedia seperti Godot atau Unity | Bisa jalankan editor atau tes headless, impor aset, dan hasilkan build yang diminta? |
| Environment 3D sinematik yang detail di PC | Unreal kalau editor, hardware, dan target pengiriman cocok. Pertimbangkan juga pipeline Unity atau Godot yang udah ada | Bawa pemain melewati satu area yang udah terang dan lengkap, lalu ukur sebelum memperluas |
| Game di dalam platform, bahasa, atau engine tertentu | Alur kerja milik platform itu, misalnya Roblox Studio atau Ebitengine untuk Go | Buktikan jalur main dan pengiriman yang nyata sejak awal |

Pilih set tool sekecil mungkin yang bisa mewujudkan ide terkuat. Kalau user minta Unreal dan editornya
nggak ada, tetap pertahankan proyek Unreal, tes yang tersedia, dan sebutkan langkah editor yang belum
diverifikasi. Untuk permintaan umum tanpa engine tertentu, pilih opsi yang bikin pemain sampai ke build
yang jalan. Hindari download besar, akun baru, dan tool berbayar kecuali diizinkan.

Kalau terpasang, `router` bisa memperjelas proyek yang udah ada. Setelah punya arah, pakai skill engine
yang cocok untuk masalah spesifik atau discipline seperti `game-feel`, `level-design`, atau
`create-game-assets` untuk pass sekarang. Lewati yang nggak nambah nilai. Bridge editor bawaan engine
sering bisa menjalankan dan memeriksa permainan langsung.

## Merencanakan game yang lebih besar

Tes bagian yang paling mungkin mengubah pilihan engine, kontrol, atau pipeline art-mu. Untuk game balap
downhill, coba satu tikungan hairpin dalam kecepatan. Bandingkan racing line yang bersih, slide terkontrol,
dan gas ditahan sambil nempel pembatas. Catat kecepatan masuk, kecepatan keluar, dan waktu ke gate
berikutnya. Kalau menggesek tembok yang menang, cek respons collision-nya sebelum mendandani lintasan.
Pemulihan yang telat harus tetap terasa mungkin. Tes ulang di tikungan lain, lalu cek ghost dan best time
tersimpan selamat setelah restart.

- **Cari skala yang pas.** Game HP yang dibagikan lewat link mungkin butuh download kecil, material
  sederhana, dan kontrol jempol. Game balap desktop bisa jadi layak punya map lebih besar, dukungan
  controller, dan suara ban yang mengikuti hilangnya grip. Pertahankan platform pilihan user. Habiskan
  budget yang ada untuk hal yang penting saat dimainkan.
- **Bikin area berikutnya lebih murah dibangun.** Kalau membantu, pisahkan rute buatan tangan, tuning, dan
  aset dari kode yang menjalankannya. Coba area kedua dengan timing dan garis pandang berbeda. Biarkan
  perbedaan nyata yang membenarkan abstraksinya.
- **Jaga dunianya koheren.** Pakai ulang skala, respons material, aturan kamera, dan isyarat suara. Cek
  tampilan paling ramai, transisi scene, retry, dan save yang dimuat setelah restart. Bawa sisa konten,
  sumber aset, dan risiko performa yang diketahui ke milestone berikutnya.

## Pahami maksud mereka

Dengarkan perubahan apa yang mau pemain rasakan atau lihat. Pakai game-nya buat menuntaskan ambiguitas,
ambil pilihan yang bisa dibalik, dan cek. Simpan terjemahan teknisnya di pekerjaan, kecuali user mau
penjelasan.

| Kata mereka | Eksperimen yang berguna |
|---|---|
| “Ruangannya harus ketularan merah karpet itu” | Coba cahaya tidak langsung atau color bounce yang di-bake. Global illumination menggambarkan perpindahan cahaya itu. Bandingkan dinding netral di area bayangan pada exposure tetap. |
| “Tampilan ray-traced” | Cari apa yang penting di referensinya, misalnya pantulan basah, bayangan kontak lembut, atau cahaya pantul. Pilih metode yang terjangkau. Untuk syarat hardware ray tracing yang eksplisit, verifikasi dukungan aktifnya atau sebutkan kekurangannya. |
| “Koinnya perlu berkilau” | Tes kilatan saat diam dan ledakan saat diambil secara terpisah. Kalau masalahnya justru kilau yang *nggak diinginkan* saat kamera bergeser, periksa aliasing. |
| “Rasanya melayang” | Amati lepas landas, waktu di puncak, jatuh, dan mendarat. Bandingkan jatuh yang lebih cepat dengan suara dan pose pendaratan yang lebih jelas. |
| “Tap-ku kerasa telat” | Cek input, perubahan state, dan respons yang tampil secara terpisah. Cari animasi yang tertunda, input buffer yang nggak ada, atau frame yang macet. |
| “Rasanya kosong” | Ikuti rute pertama. Coba landmark bergerak, perubahan yang terdengar, atau keputusan di titik pemain sekarang cuma menunggu. |
| “Bikin santai” | Coba kurangi tekanan waktu, kesalahan yang bisa dibatalkan, dan suara yang memudar lembut. Cek apakah pemain baru bisa menjelajah tanpa gagal yang mahal. |

## Terjemahkan sebuah tampilan jadi game

- **“Ultra-realistis.”** Pilih momen saat kamera mendekat. Bangun skala, pencahayaan, material, gerakan, dan
  kontak dengan tanah yang meyakinkan. Cek bayangan atau pantulan saat bergerak. Uji detail terhadap latensi
  input di resolusi yang diminta. Kalau targetnya 4K, cek dimensi output sebenarnya dan internal render
  scale.
- **“Indie” atau “cozy.”** Cari bentuk, gerakan, atau suara khas milik dunia ini. Bikin perubahan state
  penting tetap jelas walau suara dimatikan.
- **“Kejutkan aku.”** Coba beberapa ide yang sangat berbeda di kepala. Pilih satu dengan keputusan pemain
  atau payoff yang nggak biasa dan benar-benar bisa kamu wujudkan. Satu interaksi yang memikat itu alasan
  bagus buat memotong dua fitur biasa.

Pakai art proyek dulu. Pilih medium yang cocok, dari bentuk buatan tangan dan animasi prosedural sampai
imagery hasil generate yang orisinal, pack berlisensi, atau model buatan DCC. Bandingkan satu sampel yang
representatif di frame gameplay asli sebelum memperbanyak. Simpan sumber, lisensi, dan kredit untuk aset
yang dipakai. Game mungil self-contained bisa mendokumentasikan art yang digambar lewat kode dan suara
sintesis di komentar source.

Nilai di ukuran main normal. Bisakah pemain melihat peluang berikutnya saat semuanya bergerak? Kalau efek
dramatis menutupi aksi berikutnya, selesaikan itu sebelum menambah detail.
