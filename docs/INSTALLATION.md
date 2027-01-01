# Instalasi

<a id="make-a-game"></a>
## Bikin game

**Di Claude Code**, install plugin-nya. Isinya **82 skill plus router**, dan dia nambahin
[satu baris](#the-line-the-plugin-adds) di awal tiap sesi biar Claude makai skill-nya.

```bash
claude plugin install gamedev --marketplace gamedev-skills/awesome-gamedev-agent-skills
```

**Di agent lain**, jalanin ini di folder tempat kamu mau kerja. Skill yang diinstall sama, plus
[satu baris](#make-skills-start-on-their-own) ditambahin ke `AGENTS.md` proyekmu.
[Skills CLI](https://github.com/vercel-labs/skills) butuh Node.js 22.20 atau lebih baru.

```bash
npx skills add gamedev-skills/awesome-gamedev-agent-skills -y &&
  printf '\n%s\n' 'For any game-development task, load the `router` skill first and follow the skill it points to.' >> AGENTS.md
```

Perintah itu buat macOS, Linux, WSL, dan Git Bash. Kalau pakai PowerShell atau Gemini CLI, tempel
ini ke coding agent kamu:

```text
Run `npx skills add gamedev-skills/awesome-gamedev-agent-skills -y` in this project. Then
add the line below to the instruction file you read: GEMINI.md if you are Gemini CLI,
CLAUDE.md if you are Claude Code and this project or a folder above it has one, otherwise
AGENTS.md. Skip it if the line is already there:
For any game-development task, load the `router` skill first and follow the skill it points to.
```

Installer-nya bakal ngedeteksi coding agent kamu. Hapus `-y` kalau mau milih skill satu-satu atau
ngecek update dulu sebelum file lama ketimpa. Buat update nanti, jalanin bagian `npx`-nya aja,
biar barisnya nggak dobel.

Buka foldernya di agent kamu. Ceritain game yang pengen kamu mainin, atau minta perubahan di proyek
yang udah ada. [Game Loop](../README.md#game-loop) bisa bawa satu ide sampai jadi build yang bisa
dimainin dan di-playtest. Buat nyobain kontrolnya, agent kamu butuh akses ke browser, editor, atau
cara lain buat jalanin game.

<a id="make-skills-start-on-their-own"></a>
### Biar skill jalan sendiri

Agent cuma lihat daftar pendek skill, dan sering jawab tanpa buka satu pun. Baris router di bawah
nyuruh dia mulai dari router, terus router yang buka skill sesuai tugasnya. Perintah di atas udah
otomatis nambahin. Kalau kamu install dengan cara lain, tambahin sendiri atau minta agent kamu.

```text
For any game-development task, load the `router` skill first and follow the skill it points to.
```

| Agent | Taruh barisnya di |
|---|---|
| Claude Code | Nggak perlu kalau pakai [plugin](#claude-code-plugin) `gamedev` atau `router`. Selain itu, di `CLAUDE.md` kalau ada, atau `AGENTS.md` (Claude Code 2.1.277 ke atas). |
| Codex, Cursor (Grok Build), GitHub Copilot | `AGENTS.md` |
| Gemini CLI | `GEMINI.md`, atau daftarin `AGENTS.md` di setelan `context.fileName` |

**Awas: `CLAUDE.md` di folder induk juga nutupin `AGENTS.md`.** Claude Code
[ngabaiin `AGENTS.md`](https://code.claude.com/docs/en/memory#agents-md) kalau proyek atau folder di
atasnya punya `CLAUDE.md`, `.claude/CLAUDE.md`, atau `CLAUDE.local.md`, walaupun proyeknya repo Git
sendiri. File pribadi `~/.claude/CLAUDE.md` nggak dihitung. Mau pakai dua-duanya? Taruh `CLAUDE.md`
berisi `@AGENTS.md` di sebelah `AGENTS.md` kamu.

Skill masih nggak jalan? Panggil namanya: `/router` atau `/game-loop` di Claude Code dan Cursor
(`/gamedev:router` kalau pakai plugin), `$router` atau `$game-loop` di Codex.
[Codex CLI cuma nampilin nama skill](#gemini-cli--codex-cli-shared-location), jadi di situ baris ini
paling penting.

<a id="new-project-no-terminal"></a>
### Proyek baru, tanpa terminal

[Download folder proyeknya](https://gamedevskills.org/downloads/gamedev-skills.zip). Ekstrak, terus
buka **My Game** di coding agent kamu. Folder tersembunyi di dalamnya jangan dihapus. Isinya library
dan router yang sama kayak perintah di atas, plus `AGENTS.md` yang udah ada baris router-nya.

Folder ini jalan di aplikasi yang baca `.agents/skills/` atau `.claude/skills/`. Kalau lokasinya
beda, [cek direktori agent kamu](COMPATIBILITY.md#where-each-agent-looks-for-skills) dan salin isi
salah satu folder skills ke sana.

<a id="other-ways-to-start"></a>
### Cara mulai lainnya

- [Pilih skill satu-satu](#universal-installer-any-agent) buat proyek yang udah ada.
- [Install manual](#install-folders-by-hand) atau pakai dukungan plugin bawaan agent kamu di bawah.
- [Upload skill ke Claude](#claudeai) kalau pakai versi web. Tiap upload isinya satu folder skill.
- Di chat tanpa akses proyek, kamu tetap bisa [pakai contohnya sebagai brief](../README.md#game-loop).

<a id="long-sessions"></a>
## Sesi panjang

Default-nya **Arcade**. **Ultra** ngilangin batas jumlah perbaikan. Kamu bisa bilang “Kerjain sampai
dua hari, jaga build-nya tetap bisa dimainin, dan berhenti lebih cepat kalau udah beres.” Berapa
lama bisa jalan dan berapa biayanya tergantung host-nya. Kalau ragu, mulai dari batas kecil.
Permintaan visual kayak “ultra HD” cuma ngubah tampilan.

- **Codex di aplikasi desktop ChatGPT.** Kalau tersedia, nyalain **Settings → General → Persistent
  mode**. Pilih **GPT-6.3 Astra**, pilih **∞**, terus ceritain game dan budget-nya, atau ketik
  `/goal` berisi tujuan dan batas waktu. OpenAI ngingetin ini bisa makan token jauh lebih banyak.
  [Long-running work](https://learn.chatgpt.com/docs/long-running-work)
- **Claude Code.** Mulai pakai `/goal` biar Claude terus kerja antar giliran, misalnya
  `/goal Game Loop has handed over a tested build, or stop after 3 hours`. Kasih dia proyek dan cara
  jalanin game-nya. [Goal](https://code.claude.com/docs/en/goal)
- **Agent lain.** Pilih model terkuatmu, kasih proyeknya, batas waktu atau pass, dan cara jalanin
  game-nya.
- **Kalau sempat keputus.** Buka folder yang sama dan bilang “Resume Game Loop. Check the last good
  build, honor the original budget and keep going.” Kalau agent pakai
  [jurnal opsional](../skills/workflows/game-loop/references/checkpoints.md), dia nemu sendiri dari
  folder proyek. Dari tempat lain, tempel baris “Resume Game Loop from …” yang ada di akhir serah
  terima terakhir. Simpan juga file game-nya. Kalau kamu nyalain snapshot buat game satu file, agent
  bisa mulihin build terbaik ke file baru.

<a id="install-folders-by-hand"></a>
## Install folder secara manual

Skill disimpan begini:

```
skills/<category>/<name>/SKILL.md
```

Folder `<name>/` (induk langsung dari `SKILL.md`) itulah skill-nya, dan namanya sama dengan `name`
skill-nya. Buat install, salin folder `<name>/` itu (beserta `references/`, `scripts/`, `assets/`
kalau ada) ke direktori skills agent kamu. Nama skill di repo ini unik, jadi aman kalau semuanya
ditaruh di satu direktori rata.

**Kalau mau katalog lengkap, ikutin [router](../router)-nya.** Salin folder `router` ke direktori
skills yang sama, misalnya `cp -R router .claude/skills/` setelah bikin `.claude/skills/`. Skill
satuan juga bisa jalan sendiri.

Ambil dulu filenya: `git clone https://github.com/gamedev-skills/awesome-gamedev-agent-skills`, atau
download [ZIP repo](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/archive/refs/heads/main.zip)
terus ekstrak. Jalanin contoh di bawah dari folder itu di shell POSIX, dan ganti tujuannya (misalnya
`.claude/skills/`) sesuai folder di proyekmu. Di Windows, contoh PowerShell ini nyalin satu skill
Godot plus router. Ganti tujuan di dua baris itu dengan cara yang sama. Nyalin ulang bakal nimpa file
bernama sama, jadi amanin dulu editanmu. Habis itu, tambahin
[baris router](#make-skills-start-on-their-own) ke proyekmu.

```powershell
New-Item -ItemType Directory -Path .claude/skills -Force | Out-Null
Copy-Item -LiteralPath skills/godot/godot-tilemap,router -Destination .claude/skills -Recurse -Force
```

<a id="universal-installer-any-agent"></a>
## Installer universal (agent apa aja)

[Installer-nya](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add) juga
bisa nampilin katalog, nyasar ke satu agent, atau install satu skill aja.

```bash
# Preview the catalog
npx skills add gamedev-skills/awesome-gamedev-agent-skills --list

# Choose a skill
npx skills add gamedev-skills/awesome-gamedev-agent-skills --skill game-feel

# Target one agent
npx skills add gamedev-skills/awesome-gamedev-agent-skills -a cursor
```

Default-nya, CLI pakai folder proyek bersama dan nge-link ke direktori khusus tiap agent kalau perlu.
Pakai `--copy` buat salinan terpisah atau `-g` buat install di semua proyek. Cek hasilnya pakai
`npx skills list`. Ada skill yang hilang? Buka ulang proyeknya dan
[cek direktori agent kamu](COMPATIBILITY.md#where-each-agent-looks-for-skills).

<a id="claude-code-plugin"></a>
## Plugin Claude Code

Repo ini juga bisa dipakai sebagai [marketplace Claude Code](../.claude-plugin/marketplace.json).
Buat install library lengkap plus router pakai plugin bawaan di Claude Code 2.1.292 ke atas:

```bash
claude plugin install gamedev --marketplace gamedev-skills/awesome-gamedev-agent-skills
```

Di dalam sesi Claude Code, `/plugin install gamedev --marketplace gamedev-skills/awesome-gamedev-agent-skills`
jalan mulai versi 2.1.275. Kalau library-nya udah kamu install pakai skills CLI, langkah ini skip aja.
Install dua-duanya bisa bikin entri dobel.

Buat versi lebih lama, tambahin marketplace-nya dulu.

```bash
claude plugin marketplace add gamedev-skills/awesome-gamedev-agent-skills
claude plugin install gamedev@awesome-gamedev-agent-skills
```

Mau yang lebih ringan? Pilih bundle. Tiap engine dan kategori punya plugin sendiri.

```bash
claude plugin install router@awesome-gamedev-agent-skills        # routes among installed skills
claude plugin install godot@awesome-gamedev-agent-skills         # engine: godot | unity | unreal | ebitengine | web-engines | other-engines
claude plugin install disciplines@awesome-gamedev-agent-skills   # cross-engine concepts
claude plugin install genres@awesome-gamedev-agent-skills        # genre templates
claude plugin install workflows@awesome-gamedev-agent-skills     # Game Loop / jam / prototype / shipping
```

Cek pakai `/plugin` atau `/skills` di Claude Code, atau `claude plugin list` di shell. Skill plugin
dikasih awalan nama plugin, jadi buat manggil langsung ketik `/<plugin>:<skill>`, contohnya
`/gamedev:router` atau `/godot:godot-tilemap`.

Tambahin `--scope project` ke `claude plugin marketplace add` dan `claude plugin install` biar
kecatat di setelan proyek dan bisa dibagi ke tim. Buat ambil rilis baru, jalanin
`claude plugin marketplace update awesome-gamedev-agent-skills`, lalu
`claude plugin update gamedev@awesome-gamedev-agent-skills` (atau plugin yang kamu install), terus
restart Claude Code.

**Skill-mu banyak?** Default-nya, Claude Code ngasih jatah 1% context window buat daftar deskripsi
skill. Kalau penuh, deskripsi skill yang jarang dipakai bisa dibuang. Kalau tersedia, jalanin
`/skill-doctor` buat lihat pemakaian dan biaya context. Biar ringan, pakai `router` plus bundle
engine-mu. Kalau mau daftar lebih besar, baca
[jatah skill Claude Code](https://code.claude.com/docs/en/skills#skill-descriptions-are-cut-short) dan
setelan `skillListingBudgetFraction`.

<a id="the-line-the-plugin-adds"></a>
### Baris yang ditambahin plugin

Plugin `gamedev` dan `router` jalanin satu hook kecil `SessionStart`. Pas sesi mulai, juga setelah
`/clear` atau compaction, dia nampilin baris ini buat dibaca Claude:

```text
For any game-development task, load the `gamedev:router` skill first and follow the skill it points to.
```

Itu cuma `echo` biasa, biayanya sekitar 45 token. Nggak baca file, nggak ngirim apa pun ke mana pun,
dan nggak muncul di chat. Di plugin `router`, barisnya nyebut `router:router`. Bundle lain nggak
nambahin. `gamedev` udah termasuk router, jadi nggak perlu dua-duanya. Kalau dua-duanya terpasang,
Claude lihat satu baris dari masing-masing.

Cara matiinnya:

- **Di satu proyek:** jalanin `claude plugin disable gamedev@awesome-gamedev-agent-skills --scope local`
  di situ. Skill-nya di proyek itu ikut mati.
- **Skill tetap ada, barisnya hilang:** Claude Code nggak bisa matiin satu hook plugin doang. Install
  pakai [skills CLI](#universal-installer-any-agent) atau pilih bundle selain `gamedev` dan `router`.
  Kalau kamu nggak pakai hook lain, bisa set `"disableAllHooks": true` di
  [settings](https://code.claude.com/docs/en/hooks#disable-or-remove-hooks).

Biar plugin cuma aktif di proyek game-mu, jalanin perintah install di situ pakai `--scope local`.

<a id="claude-code-manual-copy"></a>
## Claude Code (salin manual)

Kalau lebih suka nyalin file daripada pakai sistem plugin:

```bash
# project-local
mkdir -p .claude/skills
cp -R skills/godot/godot-tilemap .claude/skills/

# …or every skill (names are globally unique, so flattening is safe)
find skills -name SKILL.md -type f -exec dirname {} \; | while read -r d; do
  cp -R "$d" .claude/skills/
done
cp -R router .claude/skills/
```

Buat semua proyek, salinnya ke `~/.claude/skills/`. Claude Code bisa milih skill dari
`description`-nya, dan [baris router](#make-skills-start-on-their-own) bikin peluangnya jauh lebih
gede. `/skills` buka menu interaktif.

<a id="kiro"></a>
## Kiro

```bash
mkdir -p .kiro/skills          # or ~/.kiro/skills for global
cp -R skills/godot/godot-tilemap .kiro/skills/
```

Agent default otomatis muat skill dari dua lokasi itu. Agent **custom** harus daftar lewat
`resources`:

```json
{ "name": "my-agent",
  "resources": ["skill://.kiro/skills/*/SKILL.md", "skill://~/.kiro/skills/*/SKILL.md"] }
```

Skill kepicu otomatis kalau deskripsinya cocok, atau panggil pakai `/skill-name`.

<a id="oh-my-pi-omp"></a>
## Oh My Pi (omp)

omp nemuin skill secara native, tanpa konversi. Salin folder `<name>/` tiap skill (rata, kayak di
atas) ke direktori proyek atau user:

```bash
# project-local (committed; omp walks up to find .omp/skills/)
mkdir -p .omp/skills
cp -R skills/godot/godot-tilemap .omp/skills/
cp -R router .omp/skills/

# …or every skill (names are globally unique, so flattening is safe)
find skills -name SKILL.md -type f -exec dirname {} \; | while read -r d; do
  cp -R "$d" .omp/skills/
done
```

Buat semua proyek, salin ke `~/.omp/agent/skills/`. omp juga baca path bersama `.agents/skills/`,
jadi satu salinan di situ kepakai omp, Codex, Gemini CLI, dan Copilot.

Skill kepicu otomatis dari deskripsi, atau pakai `/skill:<name>` kalau `skills.enableSkillCommands`
aktif.

<a id="gemini-cli--codex-cli-shared-location"></a>
## Gemini CLI & Codex CLI (lokasi bersama)

Dua-duanya baca `.agents/skills/`, jadi satu salinan cukup:

```bash
mkdir -p .agents/skills        # repo-local; or ~/.agents/skills for user-global
cp -R skills/godot/godot-tilemap .agents/skills/
```

Gemini CLI dan Codex juga bisa disasar lewat CLI universal, nggak perlu clone:

```bash
npx skills add gamedev-skills/awesome-gamedev-agent-skills -a gemini-cli   # or: -a codex
```

Codex juga bisa install library ini sebagai plugin native. Dia baca marketplace Claude Code di repo
ini, jadi bundle-nya sama:

```bash
codex plugin marketplace add gamedev-skills/awesome-gamedev-agent-skills
codex plugin add gamedev@awesome-gamedev-agent-skills   # or router@… plus godot@…, unity@…, web-engines@…
```

Skill plugin muncul sebagai `gamedev:<name>`. Mulai sesi baru setelah install.

- **Gemini CLI:** atur dan cek pakai `/skills`. Pas aktivasi, dia minta persetujuanmu. Gemini CLI baca
  `GEMINI.md`, jadi taruh [baris router](#make-skills-start-on-their-own) di situ.
- **Codex CLI:** lihat daftar pakai `/skills`, atau sebut `$router` atau `$godot-tilemap`. Sejak Codex
  CLI 0.176, modelnya cuma lihat nama skill tanpa deskripsi, jadi skill yang namanya nggak nyambung
  sama permintaan jarang jalan sendiri. Tambahin [baris router](#make-skills-start-on-their-own) ke
  `AGENTS.md`. Mau deskripsinya muncul lagi? Set `omit_skill_descriptions = false` di bawah
  `[features]` pada `~/.codex/config.toml`, terus restart Codex
  ([docs](https://learn.chatgpt.com/docs/build-skills#skill-descriptions-in-codex-cli)).

<a id="claude-agent-sdk-python"></a>
## Claude Agent SDK (Python)

Skill itu file di `.claude/skills/` (proyek) atau `~/.claude/skills/` (user). Opsi default `query()`
udah muat dua sumber itu. Kalau kamu set `setting_sources` sendiri, `"user"` dan `"project"` harus
tetap ada, kalau nggak skill-nya nggak ketemu:

```python
from claude_agent_sdk import ClaudeAgentOptions

options = ClaudeAgentOptions(
    cwd="/path/to/project",                 # contains .claude/skills/
    setting_sources=["user", "project"],    # only needed when overriding the default sources
    skills="all",                           # or ["godot-tilemap", ...]; adds the Skill tool for you
    allowed_tools=["Read", "Write", "Bash"],
)
```

<a id="claudeai"></a>
## Claude.ai

Skill jalan di sandbox kode Claude dan tersedia di paket Free, Pro, Max, Ultra, Team, dan Enterprise
([Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude);
cara packaging: [dokumentasi Claude skills](https://claude.com/docs/skills/how-to)).

1. Settings → Capabilities → nyalain **Code execution and file creation** (di layout Settings baru
   namanya **Create and edit files**). Di Team dan Enterprise, Owner yang ngatur lewat Organization
   settings → Plugins & skills → **Policy**. **Code execution and file creation** dan **Skills**
   dua-duanya harus aktif (di Team aktif dari awal).
2. Zip folder skill dari direktori induknya, biar folder itu (namanya persis sama dengan `name`) jadi
   root zip dan `SKILL.md` ada di dalamnya: `zip -r godot-tilemap.zip godot-tilemap/`.
3. Customize → Skills → upload ZIP-nya, terus nyalain skill-nya.

Upload folder skill secara utuh biar referensi, script, dan asetnya ikut.

<a id="cursor--windsurf--cline-native-skills"></a>
## Cursor / Windsurf / Cline (skill native)

Editor ini baca `SKILL.md` secara native, tanpa konversi ke rule file. Cara paling gampang pakai CLI
universal (`npx skills add gamedev-skills/awesome-gamedev-agent-skills -a cursor`; ganti jadi `devin`
(nulis ke `.devin/skills/`, yang diprioritasin Devin Desktop) atau `cline`). Kalau mau manual:

```bash
# Cursor (Grok Build) — project; use ~/.cursor/skills for global. Cursor also reads .agents/skills and .claude/skills
mkdir -p .cursor/skills && cp -R skills/godot/godot-tilemap .cursor/skills/

# Windsurf / Devin Desktop — .devin/skills is preferred; .agents/skills and the legacy
# .windsurf/skills are also read. Global: ~/.config/devin/skills/ or ~/.codeium/windsurf/skills/
mkdir -p .devin/skills && cp -R skills/godot/godot-tilemap .devin/skills/

# Cline — also reads .clinerules/skills/ and .claude/skills/ ; global: ~/.cline/skills/
mkdir -p .cline/skills && cp -R skills/godot/godot-tilemap .cline/skills/
```

Salin `router` ke direktori yang sama biar agent bisa ngerutein permintaan. Cursor, Cline, dan Devin
Desktop juga nerima `/skill-name` buat maksa satu skill. Path per agent ada di
[`COMPATIBILITY.md`](COMPATIBILITY.md).

Cursor sekarang namanya Grok Build. Aplikasi terminalnya baca `.grok/skills/` atau `.claude/skills/`,
tapi nggak baca `.agents/skills/` di proyek, jadi pengguna terminal install pakai `-a grok`:

```bash
npx skills add gamedev-skills/awesome-gamedev-agent-skills -a grok -y
```

<a id="github-copilot"></a>
## GitHub Copilot

Copilot baca skill proyek dari `.github/skills/`, `.claude/skills/`, atau `.agents/skills/`, dan skill
pribadi dari `~/.copilot/skills/` atau `~/.agents/skills/`
([docs](https://docs.github.com/en/copilot/concepts/customizations/agent-skills)). Salin skill ke salah
satu direktori itu kayak di atas, atau pakai GitHub CLI 2.90.0 ke atas, yang perintah `gh skill`-nya
masih public preview:

```bash
gh skill install gamedev-skills/awesome-gamedev-agent-skills --all           # every skill + router
gh skill install gamedev-skills/awesome-gamedev-agent-skills godot-tilemap   # one skill
```

`gh skill` nulis metadata sumber ke tiap `SKILL.md` yang diinstall, jadi `gh skill update` bisa nemu
versi baru. `--agent` dan `--scope project|user` nentuin lokasi filenya.

<a id="verify-after-installing"></a>
## Cek setelah install

Buka agent kamu dan pastiin skill-nya ada di daftar (misalnya `/skills` di Claude Code, Kiro, Codex,
atau Gemini). Terus kasih permintaan yang harusnya micu skill itu. Buat `godot-tilemap`, coba
"set up a tilemap with autotiling in Godot", dan pastiin skill-nya aktif. Router bakal nyebut skill
yang lagi dipakai. Nggak ada yang jalan? Cek apakah
[baris router](#make-skills-start-on-their-own) udah ada di file yang dibaca agent kamu.
