# butler: CI/CD, referensi flag lengkap, dan API cek update

Pendalaman untuk `itch-publish`. Baca ini untuk upload otomatis, set flag `butler push` yang lengkap, dan
memberi tahu pemain soal update. Verifikasi dengan dokumentasi utama:
[the butler manual](https://itch.io/docs/butler) (installing, login, pushing).
Terakhir diverifikasi 2026-11-11 terhadap butler v15.32.0 (rilis terbaru).

Contents:
1. Autentikasi untuk CI (`BUTLER_API_KEY`)
2. Memasang rilis butler yang udah direview di CI
3. Contoh GitHub Actions
4. Referensi flag `butler push`
5. Beri tahu pemain soal update

## 1. Autentikasi untuk CI (`BUTLER_API_KEY`)

`butler login` interaktif membuka browser — nggak berguna di CI. Sebagai gantinya, set environment variable
**`BUTLER_API_KEY`** dan butler memakainya otomatis.

Cara dapat key-nya:
- Jalankan `butler login` sekali di lokal, lalu baca dari file creds:
  - Linux: `~/.config/itch/butler_creds`
  - macOS: `~/Library/Application Support/itch/butler_creds`
  - Windows: `%USERPROFILE%\.config\itch\butler_creds`
- Atau generate di halaman **API keys** itch.io-mu (`itch.io/user/settings/api-keys`) — key yang relevan
  punya source `wharf`.

Simpan sebagai secret CI. **Jangan pernah** mencetaknya; key yang bocor ke log build publik sudah
terkompromi — revoke segera di halaman API keys.

## 2. Memasang rilis butler yang udah direview di CI

Pin rilis resmi bareng SHA-256 yang diharapkan. Contoh Linux amd64 ini pakai asset dari
[butler v15.32.0](https://github.com/itchio/butler/releases/tag/v15.32.0). Review kedua konstanta saat
meng-update; jangan ambil checksum pengganti dari endpoint yang bisa berubah di langkah install yang sama
lalu menganggapnya verifikasi independen.

```bash
set -euo pipefail
BUTLER_VERSION=15.32.0
BUTLER_SHA256=5db7b053fc9b578b86ffaf3520a12b952eb95c9225171cc5720dfbc9fe4574b3
curl -fL -o butler.zip "https://github.com/itchio/butler/releases/download/v${BUTLER_VERSION}/butler-linux-amd64.zip"
printf '%s  %s\n' "$BUTLER_SHA256" butler.zip | sha256sum -c -
unzip -jq butler.zip   # -j: the release zip keeps its files in a linux-amd64/ folder
chmod +x butler
./butler -V        # prints version; confirms it runs
```

Untuk OS/arsitektur lain, pilih asset dan digest-nya dari rilis resmi yang sama. URL channel permanen Broth
berguna buat discovery, tapi `LATEST` berubah dari waktu ke waktu dan bukan pin CI yang reproducible. Jaga
langkah install dan build tetap bebas dari kredensial publishing; uploader-nya sendiri tetap harus bisa
dipercaya sekalipun key-nya dibatasi per step.

## 3. Contoh GitHub Actions

```yaml
name: Publish to itch.io
on:
  push:
    tags: ["v*"]            # publish when you tag a release
jobs:
  butler:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      # ... your build steps produce ./build/windows, ./build/linux, etc. ...
      - name: Install butler
        run: |
          set -euo pipefail
          BUTLER_VERSION=15.32.0
          BUTLER_SHA256=5db7b053fc9b578b86ffaf3520a12b952eb95c9225171cc5720dfbc9fe4574b3
          curl -fL -o butler.zip "https://github.com/itchio/butler/releases/download/v${BUTLER_VERSION}/butler-linux-amd64.zip"
          printf '%s  %s\n' "$BUTLER_SHA256" butler.zip | sha256sum -c -
          unzip -jq butler.zip   # flatten the zip's linux-amd64/ folder
          chmod +x butler
      - name: Push builds
        env:
          BUTLER_API_KEY: ${{ secrets.BUTLER_API_KEY }}   # available only to the uploader
        run: |
          VERSION="${GITHUB_REF_NAME#v}"     # tag v1.2.0 -> 1.2.0
          ./butler push ./build/windows leafy/my-game:windows --userversion "$VERSION"
          ./butler push ./build/linux   leafy/my-game:linux   --userversion "$VERSION"
```

Untuk GitLab CI, batasi `BUTLER_API_KEY` yang protected dan masked ke job publishing dan jangan kasih ke job
build biasa. Pakai urutan install ter-pin dan verifikasi yang sama.

## 4. Referensi flag `butler push` (dicek terhadap butler v15.32.0)

| Flag | Fungsi |
|---|---|
| `--userversion <v>` | Set string versi eksplisit, bukan integer auto-increment bawaan itch. |
| `--userversion-file <f>` | Baca string versi dari file (satu baris, UTF-8, tanpa BOM). |
| `--if-changed` | Lewati push kalau hasilnya patch kosong (isi identik dengan build terakhir). |
| `--hidden` | Tandai upload hidden — **cuma** saat push membuat channel *baru*; error di channel yang udah ada. |
| `--ignore '<glob>'` | Kecualikan file yang cocok; bisa diulang (`--ignore '*.pdb' --ignore '*.dSYM'`). Dua tanda hubung. |
| `--dry-run` | Daftar semua file yang bakal di-push (+ ringkasan); nggak upload apa pun dan nggak butuh login. |
| `--no-auto-unzip` | Push folder berisi satu `.zip` sebagai satu file utuh. Secara default (`--auto-unzip`) butler mem-push isi zip-nya. |
| `--dereference` | Ikuti symlink dan upload salinan targetnya (build lebih besar; hati-hati). |
| `--fix-permissions` | Aktif secara default: mendeteksi executable Mac dan Linux dan men-set bit executable-nya. `--no-fix-permissions` mematikannya. |
| `--auto-wrap` | Aktif secara default: kalau source path-nya bundle `.app` macOS, bundle dipertahankan sebagai folder teratas build. |
| `-i, --identity <file>` | Baca/simpan kredensial dari file lain, buat pakai beberapa akun itch.io di satu mesin. |

Target juga bisa dikasih sebagai game ID numerik atau URL halaman game
(`butler push ./build https://leafy.itch.io/my-game:windows`).

Command terkait:

| Command | Fungsi |
|---|---|
| `butler login` / `butler logout` | Otorisasi / hapus kredensial lokal (alur browser). |
| `butler version` | Cetak versi butler (memastikan install + PATH). |
| `butler which` | Cetak path lengkap binary butler yang jalan. |
| `butler status <user>/<game>` | Daftar channel dan build/versi terakhirnya. |
| `butler push-preview <dir> <user>/<game>:<ch>` | Tampilkan `NEW/MODIFIED/DELETED/SAME` vs build terakhir; tambah `--changes-only` buat sembunyikan yang nggak berubah. Butuh login; nggak upload apa pun. |
| `butler validate <dir>` | Cek folder build dan manifest `.itch.toml`-nya, kalau ada. Offline. |
| `butler upgrade` | Update butler ke versi terbaru. |

Catatan:
- Pemrosesan: setelah push, build langsung live lewat patch "default" yang cepat; itch.io lalu membuat ulang
  patch yang dioptimasi (lebih kecil) di background — sekitar 30 menit untuk game besar, statusnya ada di
  daftar build channel. Pemain nggak pernah terblokir karenanya.
- Kerja dari host remote/SSH: `butler login` mencetak URL; buka di lokal, salin alamat halaman hasil redirect
  (yang nggak ke-load), lalu tempel balik ke terminal.

## 5. Beri tahu pemain soal update (tanpa auth)

Pemain yang download langsung (bukan lewat app itch) nggak auto-update. Query user-version terbaru untuk
sebuah channel dan beri tahu mereka di dalam game:

```text
GET https://api.itch.io/wharf/latest?target=<user>/<game>&channel_name=<channel>
# or by numeric game_id (from the Edit game page URL):
GET https://api.itch.io/wharf/latest?game_id=<id>&channel_name=<channel>

Response: { "latest": "1.2.0" }   // omitted if the latest build has no user-version
```

Bandingkan `latest` dengan versi build-mu (push dengan `--userversion`) dan tampilkan pesan "update
available". Game privat mengembalikan error "invalid game" supaya judul yang belum rilis nggak bocor.
