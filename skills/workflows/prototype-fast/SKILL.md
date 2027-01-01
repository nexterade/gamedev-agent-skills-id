---
name: prototype-fast
description: >
  Builds a quick throwaway prototype to answer one question, usually "is this mechanic
  fun?", or scopes a vertical slice for a pitch. Use for "prototype this", a quick
  playable test of one idea, a greybox or whether to keep prototype code. Not for
  "make me a game" or a whole game (game-loop), jam deadlines (game-jam) or level
  blockouts (level-design).
---

# Prototype Fast

Bikin satu mekanik bisa dimainin secepatnya, buat tahu layak dibangun atau nggak. Hasilnya berupa
**keputusan** (lanjut, buang, atau setel ulang) yang ditulis di `BRIEF.md`, bukan produk. Slice buat
pitch juga bisa nunjukin target kualitas.

## Kapan dipakai

- Ngetes satu mekanik atau ide “gimana kalau”, bikin slice cepat dari satu interaksi, atau ngurangin
  risiko sebuah ide sebelum ngabisin banyak waktu.

**Bukan buat:** jam dengan deadline dan submission (`game-jam`); layout dan blockout level
(`level-design`); rilis (`steam-publish`, `itch-publish`); build produksi fitur yang udah terbukti
(skill engine atau genre).

## Alur kerja

1. **Tulis brief-nya dulu** di `prototypes/<idea>/BRIEF.md` (Pattern 1): ketidakpastian yang bisa
   ngubah desain, core verb (aksi utama), sinyal lanjut dan buang, dan timebox dari user. Konfirmasi
   ke user, kecuali permintaannya udah nyebut pertanyaannya. Dua pertanyaan berarti dua prototipe.
   Satu prototipe yang ngetes semuanya nggak mutusin apa-apa.
2. **Anggap bakal dibuang, dan isolasi.** Bikin di `prototypes/<idea>/` (di Unity,
   `Assets/Prototypes/<idea>/`) atau scene tes yang nggak pernah di-import game utama. Hard-code nilai
   sebagai konstanta bernama (langkah 4). Satu file juga boleh. Tambahin struktur cuma kalau user
   bilang kodenya bakal berkembang, lalu ikutin arsitektur yang ada. Prototipe yang pura-pura jadi
   kode produksi bakal membusuk di codebase rilis.
3. **Greybox semuanya kecuali aksi utamanya.** Kotak, kapsul, font default engine, tanpa audio atau
   satu bunyi beep debug. Kalau pertanyaannya bergantung ke musik, lighting, atau kamera, bagian itu
   dibikin beneran juga.
4. **Pasang alat ukur.** Tampilin nilai yang dinilai (kecepatan, jendela timing, waktu sampai berhasil
   pertama) di HUD debug atau trace. Taruh nilai setelan sebagai konstanta di atas file, biar nyetel
   ulang cukup ubah satu baris.
5. **Jalanin sendiri dulu** (Verify). Coba mekaniknya, sengaja bikin salah, terus ulang. Tes sendiri
   nunjukin mekaniknya jalan, bukan apakah orang lain mau main lagi.
6. **Cari playtest tanpa dikasih arahan.** Minta user main tanpa penjelasan dan laporin: apakah dia
   ngelakuin aksi utamanya tanpa disuruh, berapa lama, main lagi nggak, apa yang kerasa aneh? Kalau
   ada orang lain yang bisa main, minta user ngamatin dan laporin hal yang sama.
7. **Putusin berdasarkan brief** dan tambahin baris RESULT di `BRIEF.md`: keep (rencanain tulis ulang
   di proyek asli), kill (satu baris soal pelajarannya), atau retune (ubah satu konstanta, main lagi).
   Kalau belum ada playtest, tandain hasilnya sementara.

### Kalau targetnya vertical slice

Publisher yang lihat semenit gameplay perlu nangkep janji game-nya dan seberapa bagus tim bisa
ngewujudinnya. Pilih potongan yang mewakili, ada keputusan, konsekuensi, dan imbalan. Kontrol,
mekanik andalan, kamera, feedback, dan tampilan yang dituju harus beneran. Satu encounter buatan
tangan boleh gantiin level procedural. Preview toko bisa di-mock, peta dunia bisa di-skip kalau dua
itu nggak penting. Tandain konten yang direkayasa di catatan pitch.

Tes slice-nya dari launch dingin sampai imbalan dan satu retry. Cek performa di mesin presentasi.
Demo linear pun harus tetap merespons kesalahan. Kalau user cuma minta rencana, jelasin apa yang
ditunjukin dan apa yang dipotong tanpa bikin proyek.

## Patterns

### 1. `BRIEF.md`

```text
QUESTION:   The one thing this must prove, ideally yes/no.
CORE VERB:  The single action the player repeats.
THROWAWAY:  yes (default) | no, because ...
TIMEBOX:    e.g. 60 min; stop when it ends, even if unfinished.
KEEP IF:    observable signal (see Pattern 3).
KILL IF:    observable signal.
RESULT:     <date> keep | kill | retune - evidence from the playtest
```

### 2. Only the verb is real (engine-neutral pseudocode)

```text
const RUN_SPEED = 8.0, JUMP_VELOCITY = 12.0, GRAB_WINDOW = 0.15   # tune here

on update(dt):
    read_input()
    apply_core_mechanic(dt)                  # the only thing being tested
    draw_box(player)                         # a box, not a sprite
    draw_debug_hud(speed, airtime, window_hits, time_to_first_success)
    # enemies, menus, saves, audio, art: stubbed or absent
```

### 3. Keep, kill or retune

```text
KEEP when, with placeholder art:
  - a fresh player does the core verb on purpose within about 30 s, unprompted, and
  - they replay the loop without being asked.
KILL when:
  - the verb only feels good after it is explained, or
  - making it fun needs systems far beyond the prototype, or
  - art or levels are being added to avoid admitting the verb is flat.
RETUNE when one value is clearly off (too slow, window too tight): change it, play again.
```

## Verify

Jalanin ini sendiri sebelum nyerahin prototipe ke user:

1. Bisa dijalanin dari command line (perintah run atau headless engine, atau web server lokal di
   `127.0.0.1`) tanpa error di log atau console.
2. Loop-nya lengkap: mulai, lakuin aksinya, berhasil atau gagal, restart. Gerakin pakai input script
   atau run otomatis pendek kalau engine-nya bisa. Kalau nggak, mainin sekali.
3. HUD debug atau trace nampilin nilai yang disebut di brief, dan berubah sesuai harapan.
4. `git status` (atau pencarian import) nunjukin nggak ada yang berubah di luar folder prototipe, dan
   game utama nggak nge-import-nya.
5. `BRIEF.md` punya baris RESULT berisi buktinya: final setelah user playtest, atau ditandai sementara
   beserta apa yang masih butuh pemain.

## Gotchas

- **Kecepetan dipoles.** Art, menu, dan audio bikin aksi yang hambar kelihatan jadi, dan keputusan
  ketunda.
- **Nggak ada kriteria buang.** Tanpa “kill if” tertulis, semua prototipe “punya potensi” dan nggak ada
  yang dipotong. Tentuin sinyalnya sebelum ada yang sayang sama kodenya.
- **Bangun sistem, bukan mekanik.** Inventory, save, dan settings bukan pertanyaannya. Stub aja.
- **Eksperimen jadi produk.** “Keep” artinya boleh ditulis ulang di proyek asli, bukan copy-paste kode
  prototipe beserta asumsinya.
- **Prototipe di dalam codebase asli.** Eksperimen jadi kusut sama sistem rilis dan mahal buat dihapus.
- **Cuma pembuatnya yang playtest.** Pembuat udah tahu kontrol dan maksudnya. Satu pemain tanpa arahan
  ngungkap lebih banyak dalam dua menit daripada sejam main sendiri, jadi minta laporan itu, jangan
  nilai serunya sendiri. Sebelum ada, pisahin pengamatan mekanis dari tebakan soal pemain baru.

## Related skills

- `game-jam`: disiplin scope yang sama, tapi ada deadline dan submission.
- `level-design`: kalau pertanyaannya soal layout level, bukan mekanik.
- `game-feel`: juice, dipakai setelah aksi utamanya terbukti.
- Skill inti engine (`godot-gdscript`, `phaser-core`, `love2d-core`, `unity-csharp-scripting`, ...) buat
  greybox dan tulis ulang setelah keep.
