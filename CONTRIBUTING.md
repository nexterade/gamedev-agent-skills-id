# Panduan Kontribusi

Makasih udah mau bantu. Di koleksi ini, skill yang benar, ramping, dan orisinal lebih dihargai
daripada jumlah banyak.

**Mau benerin sesuatu?** Langsung kirim PR aja, nggak usah izin dulu. Kalau ada fakta yang salah di
skill dan kamu nggak sempat bikin PR,
[kasih tahu kami satu baris aja](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/issues/new?template=fix.yml).

**Mau bikin skill atau engine baru?** [Buka issue dulu](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/issues/new?template=new-skill.yml)
dan tunggu lampu hijau sebelum nulis. Tiap skill baru nambahin deskripsinya ke semua instalasi
lengkap, jadi kami nambahnya irit, dan banyak ide lebih cocok digabung ke skill yang udah ada. Habis
itu, ikutin standar penulisan di [`docs/SKILL-FORMAT.md`](docs/SKILL-FORMAT.md) dan
[checklist PR](#pr-checklist-the-rubric).

Semua direview satu orang, jadi balasannya bisa agak lama.

## Aturan dasar

- **Nggak terima skill buat satu layanan berbayar, dan nggak ada promosi.** Skill yang cuma jalan
  dengan satu layanan berbayar atau mempromosikan produk penulisnya bakal ditolak, termasuk link
  yang diselipin ke skill yang udah ada.
- **Bilang kalau kamu ikut ngerjain tool-nya.** Boleh nulis soal engine, library, atau tool buatanmu.
  Sebutin aja di issue atau PR.
- **PR tulisan AI boleh**, asal hasilnya udah kamu jalanin dan kamu bisa jawab pertanyaan soal itu.
- **Semua ditulis dari nol.** Sumbernya dokumentasi utama (docs engine dan framework, referensi
  bahasa, spek platform). Boleh pelajari skill atau proyek lain buat lihat pola umum, tapi jangan
  pernah nyalin teks atau kodenya, walaupun lisensinya ngebolehin. Sebutin versi engine atau runtime
  yang dituju contohmu, pastiin kodenya jalan, dan jangan ngarang API.

## Apa itu skill

Skill itu direktori berisi file `SKILL.md`, plus resource opsional yang bantu alur kerjanya. Letaknya
di kategori yang sesuai di dalam `skills/`:

```
skills/<category>/<skill-name>/
├── SKILL.md
├── agents/openai.yaml # optional Codex UI metadata
├── references/        # optional deeper material
├── scripts/           # optional deterministic helpers
└── assets/            # optional templates and starter files
```

Nama direktori **wajib sama** dengan field `name` di frontmatter.

Mulai dari [`templates/SKILL.template.md`](templates/SKILL.template.md).

<a id="pr-checklist-the-rubric"></a>
## Checklist PR (rubrik)

Skill siap di-merge kalau semua ini terpenuhi:

- [ ] **Frontmatter valid.** `name` maksimal 64 karakter, cuma huruf kecil/angka/tanda hubung, nggak
      diawali atau diakhiri tanda hubung, dan sama dengan nama folder. Field frontmatter yang boleh
      di-commit cuma `name` dan `description`.
- [ ] **Deskripsi berfungsi sebagai pemicu.** `description` nggak kosong, maksimal 1024 karakter,
      jelasin *skill ini ngapain* dan *kapan dipakai*: engine dan tugasnya di depan, kata-kata yang
      biasa diketik user, plus klausa `Not for ...` yang nyebut skill tetangganya.
- [ ] **Isi ramping.** `SKILL.md` di bawah sekitar 500 baris, materi detail masuk `references/`.
      Nggak usah ngulang yang udah diketahui model pintar.
- [ ] **Gotchas.** Satu heading `## Gotchas` berisi jebakan nyata (gejala → penyebab → solusi).
- [ ] **Cek akhir yang bisa dijalanin.** Alurnya ditutup sesuatu yang bisa agent jalanin (script,
      run headless, test, build log, grep). Sebutin cek manual yang tersisa dan apa yang harus
      dilihat. Minta input cuma kalau itu ngubah langkah berikutnya.
- [ ] **Referensi jelas kapan dibaca.** File di atas 100 baris dibuka dengan daftar isi, dan
      referensi nggak nge-link ke referensi lain.
- [ ] **Catatan versi bertanggal.** Fakta yang bisa basi ditaruh di `## Version notes` dengan
      "Last verified YYYY-MM-DD".
- [ ] **Evals.** Skill baru nambah 3 prompt should dan 1 near-miss ke `evals/triggers.json`
      ([format](evals/README.md)).
- [ ] **Progressive disclosure.** Nama + deskripsi cukup buat nentuin relevansi, isinya baru dimuat
      kalau dibutuhin.
- [ ] **Kode benar dan versinya dikunci.** Contohnya teruji/idiomatis dan nyebut versi engine/runtime.
      Nggak ada API karangan.
- [ ] **Orisinal.** Nggak ada teks atau kode salinan, ditulis dari dokumentasi utama.
- [ ] **Link nyambung.** Semua link `references/` di skill nunjuk ke file yang ada.
- [ ] **Resource teruji.** Script punya `--help`, gagalnya aman, dan udah dicoba. Template/JSON bisa
      di-parse. `agents/openai.yaml` (kalau ada) nyebut skill di default prompt-nya. Checker proyek
      Python ada di `scripts/` dengan bentuk checker yang sama. Cek yang jalan di dalam engine
      (misalnya file `.gd` yang dijalanin pakai `godot --headless --script`) ada di `assets/` dan
      dijalanin di tempat ([detail](docs/SKILL-FORMAT.md#scripts)).
- [ ] **Validator lolos** tanpa warning baru (lihat bawah).
- [ ] **Nggak ada bahasa growth/marketing** di file mana pun yang di-commit.

## Validator

Jalanin validator sebelum push. Dia ngecek semua `skills/**/SKILL.md` dan `router/SKILL.md` sesuai
kontrak penulisan, plus link resource, metadata UI OpenAI, aset JSON, cakupan router, hitungan
katalog, dan manifest plugin:

```bash
python scripts/sync-catalog.py    # only when you add, rename or remove a skill
python scripts/validate-skills.py --strict
```

Kalau ada yang gagal, exit code-nya bukan nol dan laporannya ditampilin. Dia juga nyetak baris
`WARNING` buat aturan penulisan (klausa `Not for` atau heading `## Gotchas` hilang, referensi panjang
tanpa daftar isi, referensi nge-link ke referensi). CI pakai `--strict`, jadi warning dianggap error.

Cek file trigger eval dengan cara serupa:

```bash
python scripts/run-trigger-evals.py --check
```

Mau tahu apakah deskripsimu kepilih? Nilai pakai perintah judge yang udah kamu punya, misalnya
`claude -p` atau `codex exec -`. Lihat [`evals/README.md`](evals/README.md).

Kalau Claude Code terpasang, `claude plugin validate --strict .` juga ngecek
`.claude-plugin/marketplace.json` pakai schema marketplace Claude Code (sintaks JSON, field wajib,
nama entri, dan path relatif).

Jalanin regression test di lokal. Contoh khusus engine jalan kalau toolchain-nya tersedia.

```bash
python -m unittest discover -s tests -v
```

Situs dokumentasi dibuat dari frontmatter yang sama, jadi halaman skill muncul begitu `SKILL.md`-nya
di-commit. Buat preview lokal:

```bash
python scripts/generate-site.py     # writes _site/ (git-ignored)
python scripts/check-site.py        # per-page title/description/canonical checks
```

Buat build ulang, pakai `python scripts/generate-site.py --clean`. Output yang nggak kosong ditolak
tanpa flag ini, dan `--clean` cuma ngganti direktori yang punya penanda `.gamedev-skills-site`. Pakai
direktori baru atau kosong buat `--out`. Repo, folder induknya, root filesystem, dan output symlink
ditolak. Semua isi direktori bertanda dianggap boleh dibuang pas pakai `--clean`.

Di pull request, CI jalanin validasi strict, cek trigger, test, dan dua langkah situs. Dia juga nyoba
helper browser di Chromium dan ngecek contoh Godot di dua rilis.

<a id="game-loop-and-the-browser-suite"></a>
### Game Loop dan browser suite

Jalanin `npm ci --ignore-scripts`, `npx playwright install chromium`, dan `npm test` di `tests/web/`
pakai Node.js 24. Buat setelan test engine lokal dan cakupan tiap cek, lihat
[verifikasi Game Loop](evals/GAME-LOOP.md).

Buat bikin [download proyek](docs/INSTALLATION.md#new-project-no-terminal), jalanin
`python scripts/package-game-loop.py --out dist/game` dari checkout Git. Pakai folder baru atau
kosong. Script-nya baca bundle marketplace lengkap dari `HEAD` lalu nulis `gamedev-skills.zip` dan
`SHA256SUMS.txt`. Build Pages mem-publish dua file itu. Dua folder tersembunyi di **My Game** bikin
agent yang beda-beda bisa nemu library yang sama tanpa symlink.

Jalanin `python -m unittest tests.test_package_game_loop` buat bandingin paket dengan checkout. Khusus
development [plugin portable](scripts/game-starter/plugin.json), tambahin `--plugin` dan pilih folder
output terpisah.

Bacaan tambahan:
[best practice penulisan skill](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
dari Anthropic.

## Update router pas nambah skill

Jaga isi [router](router/SKILL.md) tetap kecil. Sebagian host cuma nampilin nama skill, atau motong
deskripsi di instalasi lengkap, jadi router juga nyimpen daftar nama.

1. **Tabel routing dan README.** Tambah baris berisi nama, trigger, dan engine terkait di
   [tabel lengkap](router/references/routing-table.md), plus satu baris di katalog README. Update isi
   router kalau skill itu ngubah langkah awal yang umum atau nyelesaiin tumpang tindih penting.
2. **Deteksi.** Buat engine atau sinyal file proyek baru, update tabel target di router dan
   [deteksi engine](router/references/engine-detection.md).
3. **Komposisi (genre).** Kalau itu genre, daftarin skill yang di-`composes:` biar dia nge-link,
   bukan ngajarin ulang dasar-dasarnya.
4. **Sisanya biar script.** Jalanin `python scripts/sync-catalog.py` dan commit perubahannya. Dia
   nulis bundle plugin, daftar **All skills** di router, dan semua hitungan skill. Kalau ada skill
   lain yang di-merge duluan, merge `main` ke branch-mu dan jalanin lagi. Konflik merge di daftar itu
   juga diberesin.
5. **Validasi ulang.** Jalanin validator (router/SKILL.md juga dicek) dan pastiin satu contoh prompt
   ngarah ke skill baru.

Router harus tetap ramping. Host yang nampilin deskripsi milihnya terutama dari `name` +
`description`, jadi deskripsi yang presisi (lihat
[Required frontmatter](docs/SKILL-FORMAT.md#required-frontmatter)) yang paling banyak ngerjain routing.

## Commit & PR

- Pakai **conventional commits**: `feat(<category>): …`, `docs: …`, `chore: …`, `fix: …`,
  `refactor: …`. Contoh: `feat(godot): add godot-tilemap skill`.
- PR harus fokus, idealnya satu skill (atau satu perubahan utuh) per PR.
- Jelasin apa yang ditambah/diubah dan gimana kamu ngetes contoh kodenya.
- `CHANGELOG.md` jangan disentuh. Kami yang nulis pas rilis, dan editan di situ bentrok sama PR lain.

## Kode etik

Saling hormat dan bangun. Anggap orang lain niatnya baik, dan fokusin review ke kerjaannya.
