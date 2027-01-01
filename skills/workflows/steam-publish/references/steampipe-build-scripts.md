# SteamPipe: build script lanjutan, branch, CI/CD, troubleshooting

Pendalaman untuk `steam-publish`. Baca ini saat satu depot dan satu `app_build.vdf` nggak cukup — banyak
platform/bahasa, filtering file, beta branch, upload otomatis, atau build yang nggak mau lolos. Semua format
file-nya **KeyValues (VDF)** milik Valve. Verifikasi dengan dokumen utama: Steamworks → SDK →
[Uploading to Steam](https://partner.steamgames.com/doc/sdk/uploading).
Terakhir diverifikasi 2026-11-11.

Contents:
1. App build script dengan depot script terpisah
2. Menjalankan build (per platform)
3. Branch (beta)
4. Upload CI/CD (login berbasis token)
5. Menjaga ukuran patch
6. Review kompatibilitas Steam Deck dan Steam Machine
7. Tabel troubleshooting

## 1. App build script dengan depot script terpisah

Untuk app dengan beberapa depot, jaga app script tetap ramping dan rujuk satu depot script per depot.
Konvensinya: `app_build_<AppID>.vdf` dan `depot_build_<DepotID>.vdf`.

```text
// scripts/app_build_1000.vdf  — game 1000 with a Windows depot (1001) and a content depot (1002).
"AppBuild"
{
    "AppID"       "1000"
    "Desc"        "1.2.0"
    "ContentRoot" "..\content\"
    "BuildOutput" "..\output\"

    // Optional top-level switches:
    // "Preview" "1"          // dry run: write manifest/logs, upload nothing
    // "SetLive" "beta-qa"    // auto-set live on this BETA branch (never "default")
    // "Local"   "..\..\ContentServer\htdocs"   // build to a Local Content Server instead

    "Depots"
    {
        "1001" "depot_build_1001.vdf"   // reference external depot scripts
        "1002" "depot_build_1002.vdf"
    }
}
```

```text
// scripts/depot_build_1002.vdf — file mapping, exclusions, and special file flags.
"DepotBuild"
{
    "DepotID" "1002"

    // Map a subtree into a folder inside the depot.
    "FileMapping"
    {
        "LocalPath" "bin\*"          // wildcards '*' and '?' allowed
        "DepotPath" "executables\"
        "Recursive" "1"
    }

    "FileExclusion" "*.pdb"          // drop debug symbols everywhere
    "FileExclusion" "bin\tools\*"    // drop a whole subtree

    // Mark files that the game/user writes at runtime so updates don't clobber them:
    "FileProperties"
    {
        "LocalPath"  "settings.cfg"
        "Attributes" "userconfig"    // user-modified: never overwritten, never flagged on verify
    }
    // "versionedconfig" is like userconfig but IS overwritten when you change it in the depot
    // (use only for genuine format changes/bug fixes).
}
```

Catatan:
- `ContentRoot` bisa di-override per depot di dalam `DepotBuild`.
- `InstallScript "<file.vdf>"` menandai dan menandatangani install script yang dijalankan client Steam untuk
  app apa pun yang me-mount depot itu (prasyarat, registry, shortcut). Kebanyakan game nggak butuh.
- Script boleh dinamai apa saja; konvensi `app_build_<AppID>` / `depot_build_<DepotID>` cuma menjaga mesin
  build multi-app tetap rapi.

## 2. Menjalankan build (per platform)

```bash
# Windows
tools\ContentBuilder\builder\steamcmd.exe +login <account> +run_app_build ..\scripts\app_build_1000.vdf +quit

# Linux / macOS (bootstrap once, then build)
./tools/ContentBuilder/builder_linux/steamcmd.sh +login <account> +run_app_build ../scripts/app_build_1000.vdf +quit
```

Di pemakaian pertama, masukkan kredensial di prompt interaktif. Jauhkan password dari argv, shell history, dan
log. Untuk run tanpa pengawasan, siapkan dan lindungi login token seperti di section 4, bukan menambah
password ke command ini.

Bootstrap run pertama di macOS: `cd tools/ContentBuilder/builder_osx`, `chmod +x steamcmd`,
`bash ./steamcmd.sh`, lalu `exit` begitu sampai di prompt `Steam>`.

## 3. Branch (beta) — tes sebelum pelanggan melihatnya

Branch **default** itu yang didapat pelanggan. Selalu validasi build di beta branch dulu.

1. Buat branch di halaman **Builds** di App Admin. Pakai nama **tanpa spasi**; tambahkan **password** kalau
   harus privat (pemain mengetiknya di *Properties → Game Versions & Betas*). Set password-nya *sebelum* men-set
   build apa pun live di branch itu, kalau nggak isinya nggak privat.
2. Upload build-mu (steamcmd, seperti di atas), atau targetkan otomatis dengan `"SetLive" "<branch>"`.
3. Di halaman Builds: pilih branch di *Set build live for branch…*, **Preview Change**, lalu
   **Set Build Live Now**.
4. Ikut lewat client Steam: klik kanan game → *Properties* → *Game Versions & Betas* → pilih branch. Steam
   mendownload-nya, menggantikan branch yang terpasang.

Pengingat: **nggak ada** cara men-set branch `default` live secara otomatis — promosikan build beta yang udah
dites ke default secara manual kalau udah yakin. Untuk game yang udah rilis, langkah itu juga mengirim prompt
otorisasi ke Steam Mobile Authenticator milik akun yang meminta (atau SMS ke nomor teleponnya), jadi lakukan
dari akun yang udah punya salah satunya.

Game juga bisa ganti branch sendiri lewat `ISteamApps` (`GetNumBetas`, `GetBetaInfo`, `SetActiveBeta`,
`GetCurrentBetaName`) — itu kerjaan API dalam game, di luar skill ini.

## 4. Upload CI/CD (login berbasis token, tanpa password di script)

steamcmd menyimpan login token di `config.vdf` setelah login interaktif yang sukses dengan Steam Guard. CI
memakai ulang token itu, bukan password.

1. Di mesin build (atau sekali di lokal), jalankan `steamcmd +login <username>`, masukkan password dan kode
   Steam Guard, ketik `info` untuk memastikan "connected", lalu `quit`.
2. **Pertahankan `<Steam>/config/config.vdf` di antara run CI** (cache sebagai secret artifact). File ini
   memegang login token yang di-refresh.
3. Run berikutnya login **tanpa password**: `steamcmd +login <username>`.

```yaml
# GitHub Actions sketch — restore the token, then build. Never echo the token.
# Store the base64 of config.vdf as a repo secret (e.g. STEAM_CONFIG_VDF).
# Assumes steamcmd is already installed on the runner and treats ~/Steam as <Steam>.
- name: Restore steam login token
  run: |
    mkdir -p ~/Steam/config
    echo "${{ secrets.STEAM_CONFIG_VDF }}" | base64 -d > ~/Steam/config/config.vdf
- name: Upload build to Steam
  run: |
    steamcmd +login "${{ secrets.STEAM_BUILD_ACCOUNT }}" \
      +run_app_build "$PWD/scripts/app_build_1000.vdf" +quit
```

- `<Steam>` itu folder tempat steamcmd memasang dirinya, jadi tergantung cara steamcmd dipasang. Setelah login
  interaktif pertama di image yang sama, cari `config/config.vdf` yang ditulis login itu, dan pulihkan token ke
  path tersebut.
- Oper path absolut ke `+run_app_build` (seperti di atas) supaya nggak bergantung pada working directory.
- Kalau sebuah run build mencetak `Account Login Denied`, Steam Guard yang memblokir. Jalankan
  `set_steam_guard_code <code>` di steamcmd (kodenya dari email akun), lalu coba login lagi.
- Login dengan password lagi menerbitkan token Steam Guard **baru**, yang lalu wajib dipakai buat login —
  hindari di CI, atau export ulang `config.vdf` setelahnya.
- Jangan pernah mencetak atau meng-commit `config.vdf`, password akun, atau kode Steam Guard. Anggap token yang
  bocor sudah terkompromi dan amankan ulang akunnya.

## 5. Menjaga ukuran patch (biar update kecil)

SteamPipe melakukan diff di granularitas chunk ~1 MB dan cuma mengirim chunk yang berubah. Biar update nggak
bengkak:

- Jangan kompres atau enkripsi pack file sendiri dengan cara yang melintasi batas aset — perubahan kecil lalu
  menulis ulang seluruh blob terkompresi. Biarkan Steam yang mengompresi di sisinya.
- Lokalisir perubahan aset di dalam pack file; hindari mengacak urutan aset; jaga pack file sekitar ~1-2 GB dan
  dikelompokkan per level/fitur; tambah pack file **baru** untuk konten baru, jangan menulis ulang yang besar.
- Alignment pak **Unreal Engine**: build dengan `-patchpaddingalign=1048576 -blocksize=1048576` supaya
  re-alignment bergeser sebesar block size SteamPipe dan patch tetap kecil.

## 6. Review kompatibilitas Steam Deck dan Steam Machine

Review terpisah dari release review: nggak pernah memblokir rilis, tapi menentukan badge yang dilihat pemain
(Verified, Playable, Unsupported, atau Unknown sampai direview), dengan satu rating untuk Steam Deck, satu untuk
Steam Machine, dan satu untuk device SteamOS lain. Verified di Deck otomatis berarti Verified di Machine.

- **Cara direview:** Valve mengantrekan sebagian game sendiri; partner yang punya akses bisa minta lewat *Steam
  Hardware Compatibility Review* di bawah Technical Tools di halaman landing app, sambil memilih branch yang
  dites (default kalau nggak dipilih). Review build standar harus selesai dulu. Hasilnya datang lewat email;
  terbit otomatis setelah sekitar seminggu. Upload build perbaikan sebelum itu menunda penerbitan dan memicu tes
  ulang.
- **Checklist Verified (dua device):** konfigurasi controller default bisa menjangkau semua konten tanpa ubah
  setting dalam game; glyph di layar cocok dengan controller yang aktif (nggak ada glyph keyboard/mouse saat
  pakai controller — Steam Input API menangani ini); input teks membuka on-screen keyboard lewat Steamworks API
  atau menyediakan input yang bisa dipakai controller; setting default jalan di framerate yang bisa dimainkan
  (30 fps di 800p pada Deck, 1080p pada Machine); nggak ada warning "unsupported OS/GPU"; launcher apa pun bisa
  dinavigasi penuh dengan controller.
- **Cek tampilan khusus Deck:** resolusi yang didukung (disarankan 1280x800, atau 1280x720) dan nggak ada teks
  yang tingginya kurang dari 9 px di 1280x800 (disarankan 12 px).
- Game khusus Windows jalan lewat Proton; blocker khusus Proton menghasilkan Unsupported sampai Valve
  memperbaikinya dan mengetes ulang.

## 7. Tabel troubleshooting

| Gejala | Kemungkinan penyebab | Solusi |
|---|---|---|
| `Failed to get application info for app NNNNN` | App ID salah, akun nggak punya app-nya, atau config belum pernah di-publish | Verifikasi App ID di script; pastikan kepemilikan; **Publish** config app di App Admin |
| `ERROR! Failed 'DepotBuild …' status = 6` | Akun build kurang izin, atau `ContentRoot`/`LocalPath` salah/kosong | Beri *Edit App Metadata* + *Publish App Changes*; cek path relatif terhadap script dan berisi file |
| `Account Login Denied` di steamcmd | Steam Guard memblokir login otomatis | `set_steam_guard_code <code>` lalu coba lagi; simpan `config.vdf` untuk run berikutnya |
| Run berakhir dengan `Successfully finished AppID NNNNN build preview` dan nggak ada BuildID | `"Preview" "1"` masih ada di app build script, jadi nggak ada yang di-upload | Hapus `Preview` (atau set ke `0`) dan jalankan build lagi |
| Build ter-upload tapi pemain nggak dapat | Build belum di-set live, atau live cuma di beta branch | Set live di branch yang benar (default = manual) lewat halaman Builds |
| Windows ter-install, Mac/Linux nggak memasang file | Depot OS belum ditambahkan ke package | Tambahkan semua depot ke package di *Associated Packages & DLC* |
| "Invalid content configuration" saat launch | Nggak ada build yang live di branch terpilih, launch option salah, atau akunmu nggak punya depot-nya | Set sebuah build live; verifikasi launch option di *Installation*; tambahkan depot ke package Developer Comp |
| Akunmu sendiri nggak mendownload file apa pun | Depot-nya nggak ada di package yang dimiliki akunmu | Jalankan Steam dengan `-dev`, lalu `licenses_for_app <AppID>` di console buat lihat package dan depot-nya; tambahkan depot yang kurang |
| Lupa syntax command steamcmd | — | Di prompt `Steam>` jalankan `find <partial>` (misalnya `find build_installer`) buat mencetak command + argumen yang cocok |

Cek file `*.log` di `BuildOutput` (bukan console) untuk error yang otoritatif pada build yang gagal.
