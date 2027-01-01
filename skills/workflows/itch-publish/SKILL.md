---
name: itch-publish
description: >
  Publishes and updates games on itch.io with the butler CLI: butler push to user/game:channel,
  channel platform tags, HTML5 builds, --userversion and CI uploads. Use for "upload to itch", an
  HTML5 game that downloads instead of playing, a blank or 403 web build, or "invalid target". Not
  for Steam (`steam-publish`) or jam scope (`game-jam`).
---

# Publish ke itch.io (butler)

Bawa build ke halaman itch.io dan jaga tetap ter-update. Halamannya dibuat user di browser; semua
upload lewat **butler**, CLI-nya itch.io, dengan satu perintah: `butler push`. butler bandingin
sama build sebelumnya di channel itu dan cuma upload yang berubah. Urusan CI dan daftar flag lengkap
ada di `references/butler-ci.md`; limit dan aturan bertanggal ada di Version notes.

## Kapan dipakai

- Bikin atau update halaman itch.io, install atau login butler, push build, milih nama channel,
  ngasih versi upload, ngirim build jam, demo, atau rilis.
- Sinyal di proyek: `butler` di script atau CI, `BUTLER_API_KEY`, manifest `.itch.toml`.

**Bukan buat:** Steam (pakai `steam-publish`); scope dan jadwal jam (pakai `game-jam`; skill ini cuma
urusan upload); build atau export game (skill engine).

## Alur kerja

1. **Halamannya harus ada dulu.** butler cuma bisa push ke halaman yang udah ada. Minta user bikin di
   `itch.io/game/new` dan kasih URL halamannya. Setelan yang perlu diminta: *Kind of project* tetap
   **Downloadable** buat build native atau jadi **HTML** buat game browser; visibility tetap **Draft**
   (atau Restricted berpassword buat tester) sampai halamannya beres, karena publish publik pertama
   naruh game di Most Recent sekali doang.
2. **Tentuin target.** `<user>/<game>` itu alamat halaman dalam huruf kecil:
   `finji.itch.io/overland` berarti `finji/overland`. Pilih nama channel sekarang (Pattern 2) dan
   pakai terus.
3. **Install butler.** Di lokal dari `itchio.itch.io/butler` atau aplikasi itch; di CI pakai instalasi
   yang versinya dikunci dan checksum-nya diverifikasi (ada di referensi). Cek pakai `butler version`.
4. **Siapin folder build portable:** persis file yang dijalanin player. Push folder (atau satu `.zip`
   dari folder itu), jangan installer atau paket yang udah dikompres (lihat Gotchas).
5. **Dry-run dulu** dan baca daftar filenya (Verify, langkah 1). Nggak perlu login.
6. **Login.** `butler login` buka browser, jadi minta user yang jalanin dan approve. Di CI, set
   `BUTLER_API_KEY` dari secret.
7. **Push:** `butler push <dir> <user>/<game>:<channel> --userversion <version>`. Push pertama upload
   semuanya; push berikutnya ke channel yang sama cuma upload selisihnya.
8. **Beresin halaman.** Minta user, di *Edit game*: benerin tag platform (centang cuma platform yang
   build-nya udah dicoba), centang *This file will be played in the browser* buat channel HTML, jawab
   **AI generation disclosure**, atur konten dewasa di *Metadata → Classification*, lalu Save.
9. **Update berikutnya** push ke channel yang sama. `butler push-preview` nunjukin dulu apa yang bakal
   berubah.

## Patterns

### 1. Satu channel per platform

```bash
# butler push <directory-or-zip> <user>/<game>:<channel>
butler push ./build/windows leafy/my-game:windows --userversion 1.2.0
butler push ./build/mac     leafy/my-game:osx     --userversion 1.2.0
butler push ./build/linux   leafy/my-game:linux   --userversion 1.2.0
butler push ./web           leafy/my-game:html    --userversion 1.2.0  # page Kind = HTML
```

`--userversion-file build.txt` baca versi dari file. Tanpa dua flag itu, itch ngasih nomor build
otomatis yang naik terus, dan update API (lihat referensi) nggak punya versi buat dilaporin.

### 2. Nama channel nentuin tag platform awal

```text
Substring in channel name -> tag:  win / windows -> Windows   mac / osx -> macOS
                                   linux -> Linux             android -> Android
Several platforms in one channel:  butler push ./jar leafy/my-game:win-linux-mac
Convention: lowercase, dash-separated (windows-beta, osx-demo, soundtrack).
No CPU-architecture tag: name the channel (windows-arm64) if you ship several.
Tags are only the first guess; fix them on Edit game.
```

### 3. Push dengan filter, tersembunyi, dan kondisional

```bash
butler push ./build leafy/my-game:windows --ignore '*.pdb' --ignore '*.dSYM'   # repeatable
butler push ./build leafy/my-game:windows-beta --hidden    # only when CREATING a channel
butler push ./build leafy/my-game:windows --if-changed     # skip an empty patch (CI reruns)
butler status leafy/my-game                                # channels, builds, versions
```

## Verify

Jalanin ini sendiri dan laporin hasilnya:

1. `butler push <dir> <user>/<game>:<channel> --dry-run` (plus flag `--ignore` yang sama) nampilin
   semua file dan ditutup `Would push <size> (<n> files, ...)`. Nggak butuh kredensial. Pastiin
   executable (atau `index.html` di root buat HTML) ada, dan symbol, file editor, serta installer
   nggak ikut. Buat HTML, cek juga jumlah dan ukuran file terhadap limit di Version notes.
2. `butler validate <dir>` (offline) exit 0. Tanpa `.itch.toml`, dia nampilin file yang bakal
   dijalanin aplikasi itch; kalau ada, dia gagal pas parse error atau path action-nya hilang.
3. Setelah push beneran, `butler status <user>/<game>` nampilin channel dengan build dan user-version
   baru. Processing selesai di background; build-nya udah bisa di-download.
4. Minta user buka halamannya dalam keadaan logout (atau private window), download atau mainin, dan
   laporin apakah jalan.

## Gotchas

- **Nge-push installer.** itch nge-patch build portable; installer `.exe`/`.msi` ngerusak patching dan
  auto-update aplikasi itch, dan bisa butuh hak admin yang player nggak punya.
- **Build udah dikompres.** Arsip terkompres, atau arsip berisi arsip, bikin tiap patch raksasa karena
  perubahan kecil nulis ulang semuanya. Push file biasa, butler yang kompres.
- **Folder isinya cuma satu `.zip`.** butler ngekstrak dan nge-push isinya biar nggak zip dalam zip.
  `--no-auto-unzip` upload zip itu sebagai satu file utuh.
- **Game HTML5 malah ke-download.** Ada dua setelan, dan nama channel nggak ngatur keduanya: **Kind**
  halaman = HTML, dan channel dicentang dimainin di browser di *Edit game*.
- **HTML5 blank atau 403.** `index.html` harus di root upload. CDN-nya case-sensitive, nyajiin game
  dari subfolder (path absolut `/` rusak, pakai path relatif), ngasih 403 buat URL folder, dan cuma
  ngebolehin request HTTPS ke domain lain. Jaga build dalam limit HTML5 di Version notes.
- **Jualan game web.** Halaman HTML cuma nerima pembayaran berupa donasi; jadiin Downloadable kalau
  mau dijual.
- **`invalid target (bad user)` / `(bad game)`.** Target harus persis sama dengan alamat halaman, huruf
  kecil, dan halamannya udah ada.
- **Struktur `.app` macOS hilang.** Push folder `.app`-nya langsung (atau induknya); butler nyimpen
  bundle sebagai folder teratas dan secara default nyalain executable bit di binary Mac dan Linux.
- **`--hidden` di channel yang udah ada bikin error.** Flag itu cuma berlaku pas push-nya bikin
  channel. Buat unhide, lewat *Edit game*.
- **Typo nama channel bikin download dobel.** `windows` dan `win-final` itu file terpisah di halaman.
- **Halaman berbayar di-delist atau payout dibekukan.** Payment processor nolak sebagian tema, dan
  konten dewasa wajib diklasifikasiin. Minta user cek FAQ creator itch.io sebelum pasang harga.
- **API key nongol di log CI.** `BUTLER_API_KEY` yang kecetak udah bocor; langsung revoke di halaman
  API keys.

## References

- Baca `references/butler-ci.md` kalau upload dari CI (GitHub Actions atau GitLab), install butler
  versi terkunci, butuh flag yang nggak ada di atas, atau nambah cek update di dalam game.
- Docs utama: [butler manual](https://itch.io/docs/butler/),
  [HTML5 uploads](https://itch.io/docs/creators/html5),
  [quality guidelines](https://itch.io/docs/creators/quality-guidelines) (tagging, AI disclosure,
  delisting).

## Related skills

- `steam-publish`: game yang sama di Steam lewat SteamPipe.
- `game-jam`: kebanyakan jam jalan di itch.io; skill ini ngurus upload-nya.
- `prototype-fast`: bagiin prototipe awal di halaman Draft atau Restricted.

## Version notes

Last verified: 2026-11-30.

- **butler:** rilis terbaru v15.32.0 (2026-10-06). Semua flag di halaman ini udah dicek ke `--help`-nya;
  `push --dry-run` dijalanin tanpa kredensial.
- **Limit upload HTML5:** maksimal 1.000 file, total 500 MB setelah diekstrak, 200 MB per file, 240
  karakter per path; nama file case-sensitive UTF-8. itch.io bisa naikin limit kalau diminta.
- **Ukuran build:** backend nolak build di atas 30 GB tanpa kompresi.
- **AI disclosure:** proyek berisi konten AI generatif wajib bilang di bagian AI Disclosure; halaman
  game asset, soundtrack, game fisik, komik, dan buku tanpa itu bisa di-delist. AI game tradisional
  (pathfinding, procedural generation, dynamic difficulty) nggak perlu tag.
- **Most Recent:** halaman masuk Most Recent cuma pas publish publik pertama; halaman Draft dan
  Restricted nggak didaftar.
- Sumber: [butler releases](https://github.com/itchio/butler/releases/tag/v15.32.0),
  [Pushing builds](https://itch.io/docs/butler/pushing.html),
  [HTML5 uploads](https://itch.io/docs/creators/html5),
  [quality guidelines](https://itch.io/docs/creators/quality-guidelines),
  [access control](https://itch.io/docs/creators/access-control).
