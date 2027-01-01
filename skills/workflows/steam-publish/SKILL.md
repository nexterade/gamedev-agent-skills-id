---
name: steam-publish
description: >
  Publishes or updates a game on Steam with Steamworks and SteamPipe: depots, app_build .vdf
  scripts, steamcmd uploads, beta branches, SetLive, store review and Coming Soon. Use for
  steamcmd, ContentBuilder, "Failed to get application info", Steam Deck Verified or "ship it on
  Steam". Not for itch.io (`itch-publish`) or Steamworks SDK calls in game code.
---

# Publish ke Steam (Steamworks + SteamPipe)

Bawa build yang udah jadi sampai ke halaman store Steam yang live. Ada dua jalur paralel dan
dua-duanya harus di-approve sebelum rilis: **halaman store** (presence) dan **build** (upload SteamPipe
plus checklist Game Build). Agent nulis dan ngecek build script serta jalanin steamcmd; langkah di
situs partner itu bagian user, jadi minta dia ngerjain dan ngasih ID yang dihasilkan. Detail build
script, CI, dan troubleshooting ada di `references/steampipe-build-scripts.md`. Biaya, masa tunggu,
dan lama review ada di Version notes paling bawah.

## Kapan dipakai

- Nyiapin app Steam, ngatur depot dan package, nulis `app_build_*.vdf` / `depot_build_*.vdf`, upload
  pakai steamcmd, ngelola beta branch, lolos review store dan build, serta rilis atau update game.
- Sinyal di proyek: `steam_appid.txt`, folder `tools/ContentBuilder/` dari Steamworks SDK, build script
  `*.vdf`, steamcmd di CI.

**Bukan buat:** itch.io (pakai `itch-publish`); strategi harga, pajak, atau nasihat hukum (arahin user
ke docs Steamworks dan penasihatnya sendiri).

**Integrasi Steamworks SDK di luar cakupan.** Buat `SteamAPI_Init`, achievement, stats, Steam Input,
overlay, Cloud, lobby, atau networking di kode game, baca
[Steamworks API overview](https://partner.steamgames.com/doc/sdk/api) dari Valve dan pakai binding
engine-nya: [GodotSteam](https://godotsteam.com/) buat Godot,
[Steamworks.NET](https://steamworks.github.io/) atau Facepunch.Steamworks buat Unity dan C#, atau
plugin Online Subsystem Steam di Unreal. Skill ini cuma pakai `tools/ContentBuilder` dari SDK.

## Setup sekali aja (dikerjain user)

1. **Akun partner dan biaya Steam Direct.** Minta user selesaiin onboarding (identitas legal, bank,
   pajak) dan bayar biaya per app, lalu kasih **App ID**. Verifikasi pajak dan, buat beberapa game
   pertama, masa tunggu antara bayar dan rilis jalan dalam hari kalender, jadi bayarnya jauh sebelum
   tanggal launch (angkanya di Version notes).
2. **Akun khusus build.** Minta user bikin akun Steam terpisah di grup partner dengan izin **Edit App
   Metadata** dan **Publish App Changes To Steam** aja. Pasang Coming Soon dan rilis juga butuh
   **Manage pricing and discounts**, yang nggak diperlukan akun build. Setelah rilis, nge-set build
   live di `default` ngirim konfirmasi ke Steam Mobile Authenticator atau HP akun itu, jadi akun yang
   ngelakuin harus punya.
3. **Steamworks SDK** di mesin upload. Yang dipakai cuma `tools/ContentBuilder/`: `builder*/` isinya
   steamcmd per OS, `content/` file yang didapat player, `scripts/` file `.vdf`, `output/` log dan
   cache chunk.

Jangan pernah commit password akun atau token login `config.vdf` steamcmd. Referensi punya alur token
CI yang didukung.

## Alur kerja

1. **Konfigurasi app di App Admin.** Minta user ngerjain dan laporin ID depot:
   - *Installation*: satu launch option per OS. Exe di subfolder ditulis di field Executable tanpa
     slash atau titik di depan. Di macOS, arahin ke `Game.app`, bukan binary di dalamnya (lihat
     Gotchas).
   - *Depots*: satu depot per kelompok file ("Base Content", "Windows Content"). Biarin *[All
     languages]* / *[All OSes]* kecuali depot-nya memang khusus OS atau bahasa.
   - *Associated Packages & DLC*: masukin semua depot ke package **Developer Comp** dan package store,
     kalau nggak, nggak ada yang punya kontennya (termasuk developer).
   - **Publish** konfigurasinya. Konfigurasi yang belum di-publish itu penyebab upload gagal paling
     umum.
2. **Jalur halaman store.** Minta user isi aset, deskripsi, tag, trailer, dan system requirements,
   lalu lengkapi **Content Survey** (konten umum, konten dewasa, AI generatif) sebelum submit. Terus
   **Mark as ready for review**. Approval nggak otomatis nerbitin halaman: harus ada yang klik **Post
   as Coming Soon**, dan masa minimum Coming Soon cuma jalan selama halamannya publik.
3. **Tulis build script.** Satu depot: `app_build` minimal di bawah. Banyak depot atau platform: satu
   `depot_build_<DepotID>.vdf` per depot (referensi, bagian 1).
4. **Cek script** pakai `scripts/check_steam_build.py` dan benerin semua ERROR. Habis itu run pertama
   pakai `"Preview" "1"`, yang cuma nulis log dan manifest tanpa upload.
5. **Upload.** Hapus `Preview`, jalanin steamcmd pakai akun build (Pattern 3). File dipotong sekitar
   1 MB, cuma chunk baru yang di-upload, dan dapat **BuildID** global.
6. **Set build live di beta branch dulu.** Bisa lewat `"SetLive" "<beta>"` di script, atau di
   `https://partner.steamgames.com/apps/builds/<AppID>`, **Preview Change** lalu **Set Build Live
   Now**. Minta user install branch itu dan laporin game-nya jalan di semua OS yang ditulis di halaman
   store. Baru promosiin ke `default` secara manual: `default` nggak bisa di-set dari script.
7. **Review build.** Store presence harus di-submit duluan. Valve nge-review build yang live di
   `default`: hampir final, jalan di semua OS yang terdaftar, dengan semua fitur yang diklaim di
   halaman store. Minta user lengkapi checklist Game Build dan **Mark as ready for review**. Ada satu
   item yang butuh seseorang jalanin game lewat tombol **Play** Steam dan main minimal lima menit,
   dalam 7 hari terakhir atau sejak build terakhir kalau itu lebih lama. Review cuma sekali; update
   berikutnya nggak di-review ulang.
8. **Rilis.** Game nggak pernah rilis sendiri. Kalau dua jalur udah di-approve dan masa Coming Soon
   udah lewat, user klik **Release App**, **Publish Now**, lalu **Release Now**.
9. **Update berikutnya:** upload, set live di beta, tes, promosiin ke `default`.

## Patterns

### 1. App build script minimal: `app_build_1000.vdf` di folder scripts ContentBuilder

```text
// AppID 1000 with one depot (1001): upload everything under ../content recursively.
// VDF is Valve KeyValues: "key" "value", braces for nesting. Adjust IDs to your app.
"AppBuild"
{
    "AppID"       "1000"                 // your App ID
    "Desc"        "1.0.0 launch build"   // internal only; shown in Your Builds

    "ContentRoot" "..\content\"          // root of files to upload (relative to this file)
    "BuildOutput" "..\output\"           // logs + chunk cache

    "Depots"
    {
        "1001"                           // your Depot ID
        {
            "FileMapping"
            {
                "LocalPath"  "*"         // all files from ContentRoot
                "DepotPath"  "."         // mapped to the depot root
                "recursive"  "1"         // include subfolders
            }
        }
    }
}
```

Dua key opsional di level atas: `"Preview" "1"` (dry run: log dan manifest aja) dan
`"SetLive" "beta-qa"` (set live di beta branch itu setelah build sukses; jangan pernah `default`).

### 2. Cek build script (read-only, tanpa login)

```bash
# Paths are relative to this skill directory. Python 3.10+, standard library only.
python scripts/check_steam_build.py tools/ContentBuilder/scripts/app_build_1000.vdf
python scripts/check_steam_build.py app_build_1000.vdf --json --strict   # CI gate
```

```text
ERROR depot_build_1002.vdf:7: LocalPath "bin\*" matches no files under ../content
  fix: LocalPath is relative to the content root; check the folder names, ...
Depots:
  1001 [depot_build_1001.vdf]: 412 files, 1.8 GiB, 3 excluded, from ../content
Summary: 1 errors, 0 warnings in 3 files checked
```

Exit 0 = nggak ada error, 1 = ada error (atau warning pakai `--strict`), 2 = file nggak ada atau bukan
script AppBuild. Checker ini nerjemahin `ContentRoot` dan `LocalPath` sesuai dokumentasi SteamPipe dan
laporin, per depot, file dan byte yang bakal di-upload. Error: VDF nggak bisa di-parse, AppID/DepotID
salah atau hilang, depot nggak ada atau dobel, script depot, ContentRoot, atau InstallScript hilang,
LocalPath yang nggak cocok apa pun atau nunjuk folder polos, depot tanpa file. Warning: `SetLive` tanpa
`Preview` (lebih keras buat `default`), `Desc` hilang, build `Local`, BuildOutput di dalam ContentRoot,
key salah eja. Baca jumlah dan ukuran per depot: depot yang jauh lebih kecil dari folder build biasanya
berarti mapping-nya salah. Dia nggak pernah login atau upload; `--help` nampilin semua cek.

### 3. Upload build

```bat
REM Windows, from the SDK root. Use the build account, not an admin login.
tools\ContentBuilder\builder\steamcmd.exe ^
  +login <build_account> ^
  +run_app_build ..\scripts\app_build_1000.vdf ^
  +quit
```

Di Linux dan macOS pakai `builder_linux/steamcmd.sh` atau `builder_osx/steamcmd.sh` (referensi, bagian
2). Login pertama itu interaktif: user ngetik password dan kode Steam Guard di prompt steamcmd. Jangan
taruh password di argumen command line, karena bisa kelihatan di shell history, daftar proses, dan log
CI. Run berikutnya dan di CI pakai ulang token login yang tersimpan (referensi, bagian 4).

## Verify

Jalanin ini sendiri dan laporin hasilnya:

1. `python scripts/check_steam_build.py <app_build.vdf> --strict` exit 0, dan jumlah file serta ukuran
   tiap depot cocok sama folder build.
2. Console run `Preview` ditutup `Successfully finished AppID <id> build preview`, dan manifest di
   `BuildOutput` berisi file yang diharapkan. Di upload asli, baris yang sama harus nyebut BuildID,
   bukan `preview`; kalau masih `preview`, berarti `Preview` masih `1` dan belum ada yang ke-upload.
3. Kalau gagal, baca file `*.log` di `BuildOutput`, jangan cuma console, dan cocokin error-nya ke tabel
   troubleshooting di referensi.
4. Minta user konfirmasi BuildID muncul di halaman Builds, live di branch yang dimaksud, dan jalan dari
   branch itu di semua OS yang terdaftar.

## Gotchas

- **`default` nggak bisa di-set live dari script.** `SetLive` cuma buat beta branch; build buat pembeli
  dipromosiin manual di halaman Builds.
- **Halaman store dulu, baru build.** Build nggak bisa di-submit sebelum store presence di-submit, dan
  dua-duanya harus lolos.
- **Hitungan Coming Soon belum jalan.** Halaman yang udah di-approve tetap tersembunyi sampai ada yang
  klik **Post as Coming Soon**; masa minimum cuma ngitung hari publik.
- **Game yang di-approve nggak rilis otomatis.** Harus ada orang yang klik **Release App** di waktu
  yang dipilih.
- **AI generatif nggak ditulis di Content Survey.** Konten buatan AI yang ikut sampai ke player (art,
  audio, teks, lokalisasi) itu *pre-generated*; konten yang dibuat pas game jalan itu *live-generated*
  dan butuh penjelasan guardrail terhadap output ilegal. Tool AI yang cuma buat kerja lebih cepat
  nggak perlu ditulis. Sebagian jawaban nggak bisa diedit setelah approval tanpa Steam Support.
- **Build ditolak karena fitur kurang.** Semua fitur yang dicentang di tab Basic Info store dan semua
  OS yang terdaftar harus jalan di build yang di-review; hapus centang fitur yang belum jadi.
- **Di Mac atau Linux nggak ada file ke-install.** Depot OS-nya nggak masuk package. Tambahin semua
  depot di *Associated Packages & DLC*.
- **"Failed to get application info".** App ID salah, akunnya nggak punya app itu, atau konfigurasi
  App Admin belum pernah di-**Publish**.
- **`status = 6` pas build.** Akun build nggak punya izin buat App ID itu, atau
  `ContentRoot`/`LocalPath` nunjuk folder kosong atau salah.
- **Game macOS jalan sebagai Intel di Apple Silicon.** Launch option yang nunjuk
  `Game.app/Contents/MacOS/Game` jalan pakai arsitektur Steam client; nunjuk `Game.app` bikin macOS
  milih arsitektur terbaik di bundle.
- **Ganti setelan keamanan mepet launch.** Ganti email atau nomor HP akun build bikin dia nggak bisa
  set build live di app yang udah rilis selama beberapa hari (Version notes).
- **Beta privat bocor.** Pasang password branch sebelum set build live di situ; branch tanpa password
  kelihatan sama semua pemilik di *Game Versions & Betas*.
- **"Unknown" di Steam Deck atau Steam Machine.** Kompatibilitas hardware itu review terpisah yang
  butuh review build selesai, dan nggak pernah ngeblok rilis. Checklist-nya di referensi.
- **Token login ke-commit.** `config.vdf` dan password akun itu rahasia. Token bocor berarti akunnya
  harus diamanin ulang.

## References

- Baca `references/steampipe-build-scripts.md` kalau app punya banyak depot atau platform, butuh
  `FileExclusion`/`FileProperties`, pakai beta branch, upload dari CI, ngincer Steam Deck Verified,
  atau build-nya gagal.
- `scripts/check_steam_build.py`: jalanin sebelum tiap upload (Pattern 2); `--help` buat semua cek.

## Related skills

- `itch-publish`: game yang sama di itch.io pakai butler, sering dirilis barengan Steam.
- `game-jam` / `prototype-fast`: tahap lebih awal dari proyek yang sama.

## Version notes

Last verified: 2026-11-30. Steam suka ngubah ini; cek ulang halaman sumbernya sebelum ngutip.

- **Biaya Steam Direct:** USD 100 (atau setara mata uang lokal) per app, nggak bisa refund, balik
  setelah produknya nyampe USD 1,000 Adjusted Gross Revenue, bisa dibayar pakai metode pembayaran
  Steam apa aja kecuali saldo Steam Wallet.
- **Verifikasi pajak:** halaman Valve nyebut 2 sampai 7 hari kerja (Onboarding FAQ) dan sampai 30 hari
  (Onboarding), bisa ada permintaan dokumen tambahan; data pajak dikunci selama proses.
- **Beberapa game pertama:** 21 hari antara bayar biaya app dan rilis game itu.
- **Coming Soon:** produk baru harus publik sebagai Coming Soon minimal 2 minggu sebelum rilis.
- **Review:** review store presence biasanya 3 sampai 5 hari kerja (Release Process; Onboarding nyebut
  1 sampai 5 hari buat review halaman store dan build); Valve minta minimal 7 hari kerja sebelum
  tanggal yang kamu butuhin.
- **Ganti keamanan akun build:** nunggu 3 hari sebelum bisa set build live di app yang udah rilis. Set
  live di app rilis dikonfirmasi lewat Steam Mobile Authenticator atau SMS.
- **Review Steam Deck / Steam Machine:** hasilnya terbit otomatis setelah sekitar seminggu, kecuali
  build perbaikan di-upload duluan.
- **Launch macOS:** proses Steam client itu x86_64, jadi launch binary langsung jalan sebagai x86_64 di
  Apple Silicon.
- Sumber: [Steam Direct Fee](https://partner.steamgames.com/doc/gettingstarted/appfee),
  [Onboarding](https://partner.steamgames.com/doc/gettingstarted/onboarding),
  [Onboarding FAQ](https://partner.steamgames.com/doc/gettingstarted/faq),
  [Coming Soon](https://partner.steamgames.com/doc/store/coming_soon),
  [Review Process](https://partner.steamgames.com/doc/store/review_process),
  [Release Process](https://partner.steamgames.com/doc/store/releasing),
  [Content Survey](https://partner.steamgames.com/doc/gettingstarted/contentsurvey),
  [Uploading to Steam](https://partner.steamgames.com/doc/sdk/uploading),
  [Branches](https://partner.steamgames.com/doc/store/application/branches),
  [Steam Deck and Steam Machine Compatibility Review](https://partner.steamgames.com/doc/steamhardware/compat).
