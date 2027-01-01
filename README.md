<!-- markdownlint-disable MD033 MD041 -->

<a href="#game-loop">
  <picture>
    <source media="(max-width: 600px)" srcset="docs/assets/awesome-gamedev-mobile.jpg">
    <img src="docs/assets/awesome-gamedev.jpg" width="100%" alt="Awesome GameDev Agent Skills for Claude Code, Codex and Cursor. 82 skills, 12 engines, one install. Game Loop mockups of a lunar expedition, a downhill race and snowboarding.">
  </picture>
</a>

# awesome-gamedev-agent-skills

**Bikin game bareng AI coding agent kamu.** Ceritain aja game utuh yang kamu mau, atau sekadar
gimana rasanya lompatan karaktermu. [Router](#how-the-router-picks-skills) bakal milih apa yang
proyekmu butuhin dari [82 skill untuk 12 engine](#catalog): Godot, Unity, Unreal, Bevy, Phaser,
three.js, Roblox, dan lainnya. Skill-nya jalan di Claude Code, Codex, Cursor, GitHub Copilot,
Gemini CLI, dan [agent lainnya](#agent-compatibility).

**[Game Loop](#game-loop) itu fitur baru di 3.0.** Mulai aja dari ide kasar. Agent kamu bisa
milih engine, bikin game yang bisa dimainin, terus dipoles lewat playtest. Kalau proyekmu udah
jalan, engine dan versinya tetap dipertahankan.

Jalanin ini di folder proyekmu.

```bash
npx skills add gamedev-skills/awesome-gamedev-agent-skills -y
```

Habis itu, tambahin baris ini ke `AGENTS.md` di proyekmu, biar agent-nya milih skill yang pas
tanpa perlu disuruh. Kalau pakai Gemini CLI, taruh di `GEMINI.md`. Kalau pakai Claude Code dan
proyek (atau folder di atasnya) udah punya `CLAUDE.md`, taruh di situ.

```text
For any game-development task, load the `router` skill first and follow the skill it points to.
```

<details>
<summary>Atau tempel ini ke coding agent kamu, biar dia yang kerjain dua-duanya</summary>

```text
Run `npx skills add gamedev-skills/awesome-gamedev-agent-skills -y` in this project. Then
add the line below to the instruction file you read: GEMINI.md if you are Gemini CLI,
CLAUDE.md if you are Claude Code and this project or a folder above it has one, otherwise
AGENTS.md. Skip it if the line is already there:
For any game-development task, load the `router` skill first and follow the skill it points to.
```

Terus mulai chat baru.

</details>

**Pakai Claude Code?** Kamu bisa install plugin-nya aja. Baris tadi otomatis ditambahin di awal
tiap sesi ([apa yang ditambahin dan cara matiinnya](docs/INSTALLATION.md#the-line-the-plugin-adds)).

```bash
claude plugin install gamedev --marketplace gamedev-skills/awesome-gamedev-agent-skills
```

[Mulai cepat](#quick-start) · [Cara kerja Game Loop](#game-loop) ·
[Lihat semua skill](https://gamedevskills.org/) ·
[Mulai tanpa terminal](docs/INSTALLATION.md#new-project-no-terminal)

Skill game development open source buat AI coding agent. Dibuat dan dirawat oleh
[Abhishek Barali](https://github.com/AbhishekBarali).

[![Latest release](https://img.shields.io/github/v/release/gamedev-skills/awesome-gamedev-agent-skills)](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/releases/latest)
[![skills.sh installs](https://skills.sh/b/gamedev-skills/awesome-gamedev-agent-skills)](https://skills.sh/gamedev-skills/awesome-gamedev-agent-skills)
[![Engines checked](https://img.shields.io/badge/engines%20checked-2026--12--16-brightgreen)](docs/VERSION-SUPPORT.md)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-82%20%2B%20router-brightgreen)](skills/)
[![Format](https://img.shields.io/badge/format-Agent%20Skills-informational)](docs/SKILL-FORMAT.md)
[![Last commit](https://img.shields.io/github/last-commit/gamedev-skills/awesome-gamedev-agent-skills)](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/commits/main)
[![Sponsor](https://img.shields.io/badge/sponsor-this%20project-ea4aaa)](#sponsors)

## Sponsors

<!-- Featured sponsors first: two full-width banners (2:1 PNGs, shown at width 820), stacked with
     Mable on top and SpriteFusion under it, each in its own centred block and not side by side
     with anything. Below them, centred: a small open slot (sponsor-slot.svg, shown at width 420)
     linking to the sponsor email. When standard sponsors sign, they go in a two-per-row table of
     960x480 PNGs shown at width 380. All banners live in docs/assets/sponsors/. -->
<p align="center">
  <a href="https://mable.gg/mcp?utm_source=agds&amp;utm_medium=sponsorship&amp;utm_campaign=agds_readme_2612&amp;utm_content=banner_h&amp;ref=agds-sponsor">
    <img src="docs/assets/sponsors/mable.png" width="820"
         alt="Your AI codes it. Mable makes it look like this. 3D characters, animation, sound and music in one MCP. 500 free credits a week.">
  </a>
  <br>
  <sub>Sponsored · <a href="https://mable.gg/mcp?utm_source=agds&amp;utm_medium=sponsorship&amp;utm_campaign=agds_readme_2612&amp;utm_content=banner_h&amp;ref=agds-sponsor">Mable</a></sub>
</p>

<p align="center">
  <a href="https://www.spritefusion.com/pixel-art-generator?utm_source=github&amp;utm_medium=display&amp;utm_campaign=awesome-gamedev-skills#agent">
    <img src="docs/assets/sponsors/spritefusion.png" width="820"
         alt="Sprite Fusion. Generate polished pixel art in minutes. Create pixel art with Claude Code and Codex.">
  </a>
  <br>
  <sub>Sponsored · <a href="https://www.spritefusion.com/pixel-art-generator?utm_source=github&amp;utm_medium=display&amp;utm_campaign=awesome-gamedev-skills#agent">SpriteFusion</a></sub>
</p>

<p align="center">
  <a href="mailto:abhishekbarali6969@gmail.com?subject=Sponsoring%20awesome-gamedev-agent-skills">
    <img src="docs/assets/sponsors/sponsor-slot.svg" width="420"
         alt="Sponsor slot open. Get in touch to sponsor this repo.">
  </a>
  <br>
  <sub><a href="mailto:abhishekbarali6969@gmail.com?subject=Sponsoring%20awesome-gamedev-agent-skills">abhishekbarali6969@gmail.com</a> · Sponsors don't affect which skills the router picks.</sub>
</p>

<a id="contents"></a>
## Daftar isi

- [Mulai cepat](#quick-start)
- [Game Loop](#game-loop)
- [Kamu bisa minta apa aja](#what-you-can-ask)
- [Gimana router milih skill](#how-the-router-picks-skills)
- [Katalog](#catalog)
- [Agent yang didukung](#agent-compatibility)
- [Ikut kontribusi](#contributing)

<a id="quick-start"></a>
## Mulai cepat

Jalanin ini di folder proyekmu:

```bash
npx skills add gamedev-skills/awesome-gamedev-agent-skills -y
```

Habis itu, tambahin baris ini ke `AGENTS.md` di proyekmu, biar agent-nya milih skill yang pas
tanpa perlu disuruh. Gemini CLI bacanya `GEMINI.md`, sedangkan Claude Code baca `CLAUDE.md`
kalau proyek atau folder di atasnya punya file itu.

```text
For any game-development task, load the `router` skill first and follow the skill it points to.
```

Di Claude Code, [plugin-nya](docs/INSTALLATION.md#claude-code-plugin) udah ngerjain dua langkah itu:
`claude plugin install gamedev --marketplace gamedev-skills/awesome-gamedev-agent-skills`.

Buka foldernya di agent kamu, terus ceritain maumu. Nggak perlu nyebut nama skill. Kalau agent-nya
nggak ngambil skill apa pun, ketik `/router` (atau `/game-loop` buat game utuh) di Claude Code atau
Cursor, atau `$router` di Codex. Kalau pakai plugin Claude Code, perintahnya `/gamedev:router` dan
`/gamedev:game-loop`.

**Mulai dari nol?**

> Aku mau game platformer, karakternya bisa lompat di antara bayangan awan yang gerak.
> Cara mainnya terserah kamu.

**Udah punya proyek?**

> Lompatanku udah enak pas naik. Aku mau jatuhnya lebih cepat, terus ada debu kecil
> pas mendarat.

Ide pertama ngasih [Game Loop](#game-loop) ruang buat eksperimen. Buat yang kedua, agent bisa pakai
[game feel](skills/disciplines/game-feel/SKILL.md) plus tool movement engine-mu buat nyetel
pendaratannya tanpa ngubah gerakan naik.

[Panduan instalasi](docs/INSTALLATION.md) · [Agent yang didukung](docs/COMPATIBILITY.md)

**Tips:** ngomong aja ke agent kamu, nggak usah ngetik. Tahan satu tombol, bilang maumu, dan
kata-katamu langsung muncul di prompt.

<p align="center">
  <a href="https://github.com/AbhishekBarali/SpeakoFlow">
    <img src="docs/assets/speakoflow.png" width="640"
         alt="SpeakoFlow. Talk to your agent instead of typing. Free and open source.">
  </a>
  <br>
  <sub><a href="https://github.com/AbhishekBarali/SpeakoFlow">SpeakoFlow</a> itu aplikasi suara gratis dan open source buat Windows, macOS, dan Linux, bikinan pembuat repo ini.</sub>
</p>

<a id="game-loop"></a>
## Game Loop

> Bikinin aku game balap turunan di kota tepi laut. Aku main di PC pakai controller.
>
> Taruh aku di hatchback kuning kecil. Aku mau drifting di tikungan tajam dan balapan lawan
> ghost dari rekor terbaikku. Kasih jalan pintas lewat pasar yang hemat satu detik kalau aku
> jago. Kalau kalah tipis setengah detik, aku mau bisa ulang pakai satu tombol.
>
> Engine, gaya visual, dan musiknya kamu yang pilih. Mainin, setel setirnya sampai selip
> masih bisa kuselametin, terus kasih aku build yang bisa dibuka.

![Mockup game balap turunan. Hatchback kuning masuk tikungan kiri di 108 km/jam. Peta nunjukin tikungan berikutnya.](docs/assets/game-loop-concept.jpg)

*Mockup gameplay · Checkpoint 3 dari 6. Kamu unggul 0,42 detik dari rekormu.*

### Cara kerja Game Loop

**Kalau nempel tembok lebih cepat daripada drifting yang rapi, ngapain belajar drifting?**

[Game Loop](skills/workflows/game-loop/SKILL.md) bisa jawab pertanyaan itu dengan mainin ulang
tikungan yang sama. Kira-kira beginilah agent ngerjain prompt tadi.

1. **Pilih engine.** Agent ngecek tool apa yang bisa dia jalanin, terus milih yang cocok buat
   trek 3D, build PC, dan [input controller](skills/disciplines/input-systems/SKILL.md).
2. **Bikin satu turunan berwaktu.** Dia nyiapin mobil, kamera, checkpoint, dan restart instan.
   Waktu tercepat disimpan, jadi kamu punya ghost buat dikejar.
3. **Jajal tikungannya tiga cara.** Ngerem lebih awal, drifting, lalu nempel tembok. Dia
   bandingin kecepatan keluar dan split time, nyetel grip, dan mastiin jalur bagus itu
   menguntungkan tanpa bikin telat belok jadi mustahil diselametin.
4. **Coba rusakin balapannya.** Jalan pintasnya bisa ngelewatin checkpoint nggak? Restart
   ngehapus rekor nggak? Yang ketemu diberesin, build barunya dimainin lagi dari awal, terus
   diserahin ke kamu lengkap dengan kontrol dan apa aja yang udah dites.

Detailnya bisa kamu arahin pakai bahasamu sendiri. **“Aku mau kedengeran pas ban mulai selip”**
jadi petunjuk buat [sound design](skills/disciplines/audio-design/SKILL.md). **“Bikin matahari
mantul di kaca belakang pas aku belok”** ngarahin [Game Visuals](skills/disciplines/game-visuals/SKILL.md)
ke pantulan yang bergerak.

<details>
<summary>Dua contoh prompt lagi</summary>

**Penyelamatan di bulan**: Oksigenku tinggal 32% dan airlock masih 46 meter. Aku denger
penjelajah lain di radio. Kasih udara yang pas-pasan buat balik nolong dia kalau lompatanku
pinter. Napasku juga harus kedengeran berubah.

**Kurir atap**: Aku harus nganter surat sebelum lentera terakhir padam. Tiap atap runtuh di
belakangku. Satu tombol buat lompat, ketuk kedua buat dash. Taruh koinnya biar rute tercepat
kebaca tanpa harus ngelambat.

</details>

### Mau dipoles sejauh apa?

Satu “pass” itu satu perubahan yang dicoba dan dimainin ulang setelah build pertama jadi.
Perubahan yang akhirnya dibuang juga dihitung. Sebut nama setelannya (“pakai Overdrive”) atau
kasih batasanmu sendiri.

| Level | Pass perbaikan | Dipakai buat |
|---|---|---|
| **Quick Play** | Maksimal 3 | Beresin kontrol dan tombol ulang. |
| **Arcade** (default) | Maksimal 8 | Nyetel tantangan, visual, dan suara. |
| **Overdrive** | Maksimal 16 | Bandingin rute, sudut kamera, dan tempo. |
| **Insane** | Maksimal 32 | Poles bagian akhir game dan performa di adegan berat. |
| **Ultra** | Tanpa batas tetap | Kerja per milestone dan lanjut dari titik terakhir. |

> Pakai Game Loop di game balapku. Bikin tikungan terakhir lebih gampang dibaca tanpa ngubah
> kontrol. Rekor dan file save-ku jangan hilang. Berhenti setelah empat pass atau satu jam,
> mana yang duluan.

Batasan dari kamu selalu menang. **Ultra** nggak punya batas pass, jadi bisa jalan berjam-jam
dan makan token jauh lebih banyak. Tambahin batas waktu atau pass kalau perlu. Ultra itu setelan
Game Loop, bukan mode Ultra di Codex atau setelan effort di aplikasimu, dan “grafis ultra” cuma
ngubah tampilan.

Buat sesi panjang di Claude Code atau Codex, mulai dengan `/goal` biar agent terus lanjut antar
giliran, contohnya
`/goal Game Loop has handed over a tested build of my racer, or stop after 3 hours`.
Kalau agent nyimpen [jurnal](skills/workflows/game-loop/references/checkpoints.md) (opsional), dia
lanjut dari build bagus terakhir pas proyeknya dibuka lagi (atau kasih tahu dia lokasi jurnalnya).

[Mulai bikin game](#quick-start) · [Cara agent milih engine](skills/workflows/game-loop/references/direction.md) ·
[Sesi panjang](docs/INSTALLATION.md#long-sessions) · [Playtest di browser](skills/web-engines/web-game-playtest/SKILL.md)

<a id="what-you-can-ask"></a>
## Kamu bisa minta apa aja

Jelasin tugasnya pakai bahasa sehari-hari. Biasanya agent mulai dari skill di kolom kanan.

| Kamu bilang | Agent mulai dari |
|---------|-------------------------|
| "bikinin aku game, kejutin aku" | `game-loop` |
| "bikin air di bawah jembatan berkilau" | `game-visuals` |
| "mainin game browser-ku di HP dan tes tombol ulang" | `web-game-playtest` |
| "tambahin double jump ke player Godot-ku" | `godot-2d-movement` + `platformer` |
| "bikin inventory buat RPG Unity-ku" | `unity-scriptableobjects` + `rpg` + `save-systems` |
| "bikin puzzle 2D di Go pakai Ebitengine" | `game-loop` → `ebitengine-game` + `puzzle` |
| "tambahin gerakan player ke game Defold-ku" | `defold-core` + `input-systems` |
| "roguelike dungeon procedural di Godot" | `godot-tilemap` + `procedural-gen` + `roguelike` |
| "bikin player, musuh, dan tile pixel art yang senada" | `create-game-assets` + importer engine yang terdeteksi |
| "slot save enaknya dirancang gimana?" | `save-systems` |
| "publish game-ku di itch pakai butler" | `itch-publish` |

<a id="how-the-router-picks-skills"></a>
## Gimana router milih skill

[Router](router/SKILL.md) ngelakuin tiga hal tiap ada permintaan:

1. **Nyari engine kamu** dari file kayak `project.godot` atau `*.uproject`, dan tetap pakai versi
   yang dikunci proyekmu. Di folder kosong, dia milih stack yang bisa dijalanin dan dites. Game
   browser kecil sering nggak butuh engine.
2. **Baca permintaanmu.** Game utuh dimulai dari Game Loop. Benerin double jump langsung ke
   panduan movement dan platformer.
3. **Cuma muat yang dibutuhin di langkah itu**, dan baca panduan tambahan kalau kerjaannya minta.
   Kalau ada tool editor yang tersambung atau test proyek, itu dipakai.

[Tabel routing](router/references/routing-table.md) · [Tes trigger](evals/README.md)

### Cara kami ngecek pemilihan skill

Kami kasih **410 permintaan** ke tiga sesi model terpisah. Tiap sesi cuma lihat nama dan deskripsi
skill, lalu ngerjain permintaannya per batch. **96.85%** skill yang mereka pilih sesuai harapan, dan
mereka nemu **99.21%** skill yang dibutuhin tiap permintaan. Yang dites ini deskripsi versi 3.0.0,
yang memang disetel pakai sebagian besar permintaan tersebut. Apakah aplikasimu bakal muat skill
tanpa disuruh, itu tergantung aplikasinya.

Tes browser muter ulang input keyboard, mouse, dan sentuh, serta nangkep error saat runtime. Tes
jurnal mastiin sesi yang dilanjutin bisa mulihin build terbaiknya. Kami nggak ngetes di dalam
Unity Editor, Unreal Editor, atau Roblox Studio.

[Metode dan hasil](evals/GAME-LOOP.md#routing-review) ·
[Referensi desain dari OpenAI, Anthropic, dan lainnya](evals/GAME-LOOP.md#design-references) ·
[Hasil v2.0](evals/RESULTS.md) (metodenya beda, jadi angkanya nggak bisa dibandingin)

<a id="catalog"></a>
## Katalog

82 skill dalam 9 kategori, masing-masing nge-link ke `SKILL.md`-nya di bawah. Versi engine ada di
[panduan versi](docs/VERSION-SUPPORT.md). Penjelasan di tabel katalog masih bahasa Inggris.

### Engines

#### Godot — 16 ([`skills/godot/`](skills/godot/)) · Godot 4.8

| Skill | Scope |
|-------|-------|
| [`godot-gdscript`](skills/godot/godot-gdscript/SKILL.md) | GDScript 2.0: static typing, `@export`/`@onready`, `await`, porting 3.x code |
| [`godot-nodes-scenes`](skills/godot/godot-nodes-scenes/SKILL.md) | Scene tree, instancing, autoloads, checker for broken `res://` paths and uids |
| [`godot-signals-groups`](skills/godot/godot-signals-groups/SKILL.md) | Typed signals, `connect()` with Callables, event buses, groups |
| [`godot-2d-movement`](skills/godot/godot-2d-movement/SKILL.md) | `CharacterBody2D` platformer and top-down movement, slopes, one-way platforms, headless landing test |
| [`godot-tilemap`](skills/godot/godot-tilemap/SKILL.md) | `TileMapLayer`/`TileSet`: atlases, data layers, terrain autotiling, runtime `set_cell` |
| [`godot-physics`](skills/godot/godot-physics/SKILL.md) | Body and Area types (2D+3D), collision layers/masks, raycasts, Jolt |
| [`godot-ui-control`](skills/godot/godot-ui-control/SKILL.md) | `Control` nodes: anchors, containers, themes, focus, headless layout check |
| [`godot-animation`](skills/godot/godot-animation/SKILL.md) | `AnimationPlayer`, `AnimationTree` state machines, `AnimatedSprite2D`, `Tween` |
| [`godot-shaders`](skills/godot/godot-shaders/SKILL.md) | Godot shading language: `canvas_item`, `spatial` and particle shaders, headless compile check |
| [`godot-3d-essentials`](skills/godot/godot-3d-essentials/SKILL.md) | 3D cameras, lights, `WorldEnvironment`, materials, `GridMap`, headless scene check |
| [`godot-resources`](skills/godot/godot-resources/SKILL.md) | Custom `Resource` data, `.tres`, shared vs `duplicate_deep()`, threaded loading |
| [`godot-audio`](skills/godot/godot-audio/SKILL.md) | `AudioStreamPlayer` 2D/3D, buses, volume, looping, playback position for beat sync |
| [`godot-multiplayer`](skills/godot/godot-multiplayer/SKILL.md) | ENet, `@rpc`, `MultiplayerSpawner`/`MultiplayerSynchronizer`, two-instance headless test |
| [`godot-export`](skills/godot/godot-export/SKILL.md) | Export templates and presets, command-line export, web COOP/COEP headers |
| [`godot-csharp`](skills/godot/godot-csharp/SKILL.md) | C#/.NET in Godot: partial classes, `[Export]`/`[Signal]`, signals as events, GDScript interop |
| [`godot-gdscript-headless-testing`](skills/godot/godot-gdscript-headless-testing/SKILL.md) | GDScript tests with `godot --headless`, non-zero exit on failure, CI jobs |

#### Unity — 9 ([`skills/unity/`](skills/unity/)) · Unity 6.7 LTS and 6.3 LTS

| Skill | Scope |
|-------|-------|
| [`unity-csharp-scripting`](skills/unity/unity-csharp-scripting/SKILL.md) | `MonoBehaviour` lifecycle, serialization, `.meta`/GUID discipline, command-line compile and test checks |
| [`unity-input-system`](skills/unity/unity-input-system/SKILL.md) | Input System: `.inputactions`, action maps, `PlayerInput`, control schemes |
| [`unity-physics`](skills/unity/unity-physics/SKILL.md) | 3D and 2D physics: Rigidbody and Rigidbody2D, collisions, layers, raycasts, joints |
| [`unity-animation`](skills/unity/unity-animation/SKILL.md) | Animator: states and transitions, blend trees, Avatar Masks, root motion, humanoid IK |
| [`unity-scriptableobjects`](skills/unity/unity-scriptableobjects/SKILL.md) | `ScriptableObject` config assets, shared runtime variables, event channels |
| [`unity-tilemap-2d`](skills/unity/unity-tilemap-2d/SKILL.md) | Tile Palette, Tilemap Collider 2D with a Composite Collider, Rule Tiles, runtime `SetTile` |
| [`unity-navmesh`](skills/unity/unity-navmesh/SKILL.md) | AI Navigation: `NavMeshSurface` baking, `NavMeshAgent`, `NavMeshLink`, runtime rebakes |
| [`unity-build-pipeline`](skills/unity/unity-build-pipeline/SKILL.md) | Build and player settings, IL2CPP vs Mono, code stripping, scripted and CI builds, Addressables |
| [`unity-build-size`](skills/unity/unity-build-size/SKILL.md) | Build Report triage, uncompressed glTF/GLB textures, texture/audio import budgets, per-platform size levers (Web, Android, iOS, desktop, Steam) |

#### Unreal — 6 ([`skills/unreal/`](skills/unreal/)) · Unreal Engine 5.9

| Skill | Scope |
|-------|-------|
| [`unreal-blueprints`](skills/unreal/unreal-blueprints/SKILL.md) | Blueprint Classes vs the Level Blueprint, Event Graph, Cast, Interfaces, Event Dispatchers |
| [`unreal-cpp-gameplay`](skills/unreal/unreal-cpp-gameplay/SKILL.md) | C++ reflection (`UCLASS`/`UPROPERTY`), Gameplay Framework, GC-safe pointers, command-line builds |
| [`unreal-enhanced-input`](skills/unreal/unreal-enhanced-input/SKILL.md) | Input Actions, Mapping Contexts, `ETriggerEvent` bindings, remappable keys |
| [`unreal-behavior-trees`](skills/unreal/unreal-behavior-trees/SKILL.md) | Behavior Trees, Blackboards, EQS and StateTree: Observer Aborts, C++ `BTTask` nodes |
| [`unreal-niagara`](skills/unreal/unreal-niagara/SKILL.md) | Niagara systems, emitters, User parameters, spawning, bounds, GPU vs CPU sim |
| [`unreal-packaging`](skills/unreal/unreal-packaging/SKILL.md) | Shipping builds, cooking, pak/IoStore, `RunUAT BuildCookRun`, reading UAT and cook logs |

#### Ebitengine — 1 ([`skills/ebitengine/`](skills/ebitengine/)) · Ebitengine v2.10.7 · Go 1.25+

| Skill | Scope |
|-------|-------|
| [`ebitengine-game`](skills/ebitengine/ebitengine-game/SKILL.md) | Go 2D games: play-and-retry loop, input, pixel-art scaling, text, audio, tests, desktop, WASM and mobile builds |

#### Web engines — 7 ([`skills/web-engines/`](skills/web-engines/)) · Phaser 4.3 · PixiJS 8.23 · three.js r188

| Skill | Scope |
|-------|-------|
| [`web-game-playtest`](skills/web-engines/web-game-playtest/SKILL.md) | Play a browser game with real inputs, assert results and capture screenshots on desktop and touch |
| [`phaser-core`](skills/web-engines/phaser-core/SKILL.md) | Phaser 4.3 (and pinned 3.90): Game config, Scene lifecycle, loader, Phaser 3 to 4 migration |
| [`phaser-arcade-physics`](skills/web-engines/phaser-arcade-physics/SKILL.md) | Arcade Physics: bodies, velocity, gravity, colliders vs overlaps, groups, bullet pools |
| [`pixijs-rendering`](skills/web-engines/pixijs-rendering/SKILL.md) | PixiJS 8.23 for games: async init, `Assets`, `Container`/`Sprite` scene graph, pointer drag, v7 to v8 |
| [`threejs-scene-setup`](skills/web-engines/threejs-scene-setup/SKILL.md) | three.js r188 scene, camera, renderer, `setAnimationLoop`, resize, `OrbitControls`, `WebGPURenderer` |
| [`threejs-gltf-loading`](skills/web-engines/threejs-gltf-loading/SKILL.md) | glTF/GLB loading with DRACO, Meshopt and KTX2, `AnimationMixer` cross-fades, `SkeletonUtils` clones |
| [`threejs-materials-lighting`](skills/web-engines/threejs-materials-lighting/SKILL.md) | Standard, physical and unlit materials, lights, shadows, HDR environments, tone mapping |

#### Other engines — 12 ([`skills/other-engines/`](skills/other-engines/)) · Bevy · pygame · LÖVE · Defold · Roblox

| Skill | Scope |
|-------|-------|
| [`bevy-ecs`](skills/other-engines/bevy-ecs/SKILL.md) | Bevy ECS: components, `Query`/`Commands` systems, schedules, States, observers, headless tests (Bevy 0.20) |
| [`pygame-core`](skills/other-engines/pygame-core/SKILL.md) | pygame-ce event-update-draw loop, delta time, `Surface`/`Rect`, sprite groups, headless tests (pygame-ce 2.5.8) |
| [`love2d-core`](skills/other-engines/love2d-core/SKILL.md) | LÖVE callbacks, `conf.lua`, fixed steps, crisp pixel-art scaling, `love.filesystem` saves (LÖVE 11.5) |
| [`defold-core`](skills/other-engines/defold-core/SKILL.md) | Defold collections, game objects, input focus, `msg.post`, factories, collection proxies, Bob builds (Defold 1.14.2) |
| [`roblox-luau`](skills/other-engines/roblox-luau/SKILL.md) | Luau services, Instances, Script vs LocalScript vs ModuleScript, `task` library, typed Luau, selene and luau-lsp checks |
| [`roblox-datastores`](skills/other-engines/roblox-datastores/SKILL.md) | `DataStoreService`: load on join, save on leave and `BindToClose`, `UpdateAsync`, session locking, ordered leaderboards |
| [`roblox-ui`](skills/other-engines/roblox-ui/SKILL.md) | `ScreenGui`/`PlayerGui`, `UDim2` scaling, layouts, safe areas, StyleSheet, gamepad selection, touch controls |
| [`roblox-networking`](skills/other-engines/roblox-networking/SKILL.md) | Remote contracts, server authority, rate limits, hit validation, replication |
| [`roblox-characters`](skills/other-engines/roblox-characters/SKILL.md) | `CharacterAdded` lifecycle, `Humanoid`, R6/R15/custom rigs, respawn, Tools |
| [`roblox-physics`](skills/other-engines/roblox-physics/SKILL.md) | Assemblies, constraints, collision groups, `Raycast`/`Shapecast`, network ownership |
| [`roblox-studio-workflow`](skills/other-engines/roblox-studio-workflow/SKILL.md) | Safe edits to an existing place or Rojo project, proven with the right test mode or Studio MCP |
| [`roblox-simulator-economy`](skills/other-engines/roblox-simulator-economy/SKILL.md) | Simulator/tycoon/idle economy: cost curves, income per second, rebirth pacing, big numbers, paid-egg odds (Lune 0.11.2 calculator) |

### Disciplines — 16 ([`skills/disciplines/`](skills/disciplines/))

Cross-engine techniques for design and implementation.

| Skill | Scope |
|-------|-------|
| [`create-game-assets`](skills/disciplines/create-game-assets/SKILL.md) | Consistent game art: style guides, sprites, pixel art, tilesets, icons, textures, QA and licence records |
| [`game-visuals`](skills/disciplines/game-visuals/SKILL.md) | Plain-language art direction turned into lighting, reflections, particles and effects that suit the device |
| [`game-ai`](skills/disciplines/game-ai/SKILL.md) | Enemy and NPC AI: choosing FSM, BT, utility or GOAP; perception, steering, A* pathfinding |
| [`ai-behavior-trees-utility-ai`](skills/disciplines/ai-behavior-trees-utility-ai/SKILL.md) | Engine-neutral behavior tree and utility AI code: Blackboard, reactive composites, decorators, response curves |
| [`procedural-gen`](skills/disciplines/procedural-gen/SKILL.md) | Seeded RNG, dungeon layouts, wave function collapse, noise terrain, loot tables |
| [`dialogue-systems`](skills/disciplines/dialogue-systems/SKILL.md) | Branching dialogue with Ink, Yarn Spinner or a JSON graph: choices, conditions, variables, localization IDs |
| [`save-systems`](skills/disciplines/save-systems/SKILL.md) | What to serialize, slots and autosave, atomic writes, versioned migration |
| [`audio-design`](skills/disciplines/audio-design/SKILL.md) | Bus layout, decibel volume sliders, loudness, ducking, adaptive music, SFX variation |
| [`shader-programming`](skills/disciplines/shader-programming/SKILL.md) | How effects work (dissolve, outline, fresnel rim, post) in GLSL with HLSL equivalents |
| [`physics-tuning`](skills/disciplines/physics-tuning/SKILL.md) | Fixed timestep and interpolation, CCD against tunnelling, damping, solver iterations, layer matrices |
| [`level-design`](skills/disciplines/level-design/SKILL.md) | Player metrics, key and ability gating with a soft-lock check, blockouts, pacing |
| [`input-systems`](skills/disciplines/input-systems/SKILL.md) | Named actions, stick deadzones, buffered presses, rebinding with conflict checks |
| [`game-feel`](skills/disciplines/game-feel/SKILL.md) | Juice: trauma-based screen shake, hit-stop, eased tweens, squash & stretch, knockback |
| [`game-ui-ux`](skills/disciplines/game-ui-ux/SKILL.md) | HUD and menu rules: anchors, scaling, safe areas, gamepad focus, event-driven HUDs, accessibility minimums |
| [`camera-systems`](skills/disciplines/camera-systems/SKILL.md) | 2D follow with deadzone and look-ahead, third-person orbit, first-person look, split-screen |
| [`performance-optimization`](skills/disciplines/performance-optimization/SKILL.md) | Measure first: CPU- vs GPU-bound, then the biggest fix (draw calls, pooling, GC spikes) |

### Genres — 9 ([`skills/genres/`](skills/genres/))

Genre guides that build on the engine and discipline skills instead of repeating them.

| Skill | Scope |
|-------|-------|
| [`platformer`](skills/genres/platformer/SKILL.md) | Jump feel (coyote time, jump buffer, variable height, fall gravity), wall jumps, hazards, checkpoints, jump calculator |
| [`roguelike`](skills/genres/roguelike/SKILL.md) | Run structure, permadeath, meta-progression, seeded and daily runs, turn order, field of view |
| [`rpg`](skills/genres/rpg/SKILL.md) | Stats with a modifier stack, XP curves, damage formulas, items and equipment, quests |
| [`fps-shooter`](skills/genres/fps-shooter/SKILL.md) | Hitscan vs projectiles, time-to-kill, damage falloff, recoil, ADS sensitivity, lag-compensated hits |
| [`tower-defense`](skills/genres/tower-defense/SKILL.md) | Lane and maze pathing, wave pacing, targeting, armoured and flying counters, gold economy, wave-curve checker |
| [`card-game`](skills/genres/card-game/SKILL.md) | Cards as data with one effect interpreter, deck zones, trigger stack, seeded shuffles, roguelike deckbuilders |
| [`visual-novel`](skills/genres/visual-novel/SKILL.md) | Routes and endings, save-anywhere, backlog, skip-read-only, typewriter text (Ren'Py or any engine) |
| [`survival-crafting`](skills/genres/survival-crafting/SKILL.md) | Gathering, recipes and tech trees, carry weight, spoilage, needs, base building |
| [`puzzle`](skills/genres/puzzle/SKILL.md) | Match-3 cascades, Sokoban, unique-solution grids, exact undo, solver-checked levels |

### Workflows — 6 ([`skills/workflows/`](skills/workflows/))

| Skill | Scope |
|-------|-------|
| [`game-loop`](skills/workflows/game-loop/SKILL.md) | Turn an idea into a playable game, test and refine it, then replay the finished build. Can resume after a break. |
| [`game-jam`](skills/workflows/game-jam/SKILL.md) | Read the jam rules, scope to the clock, keep a cut list, check the build before submitting |
| [`prototype-fast`](skills/workflows/prototype-fast/SKILL.md) | Test a mechanic, decide what to keep, or scope a pitch slice |
| [`steam-publish`](skills/workflows/steam-publish/SKILL.md) | SteamPipe: depots, `app_build` scripts, `steamcmd` uploads, beta branches, SetLive, store review |
| [`itch-publish`](skills/workflows/itch-publish/SKILL.md) | `butler push` to channels, platform tags, HTML5 builds, `--userversion`, CI uploads |
| [`game-docs`](skills/workflows/game-docs/SKILL.md) | One-page GDD with a feature index and short per-feature notes, kept in sync with the code |

<a id="agent-compatibility"></a>
## Agent yang didukung

Tiap skill itu satu folder berisi file instruksi `SKILL.md` dalam format terbuka
[Agent Skills](https://agentskills.io). Agent kamu lihat daftar skill-nya di awal, dan baru buka
instruksi lengkapnya kalau memang dibutuhin. Skill yang sama jalan di Codex, Claude Code, Cursor,
GitHub Copilot, Gemini CLI, OpenCode, dan [agent lain yang didukung](docs/COMPATIBILITY.md). Tool
buat ngedit, build, dan playtest disediain masing-masing aplikasi.

Agent Skills itu format yang awalnya diluncurin Anthropic sebagai Claude Skills, dan dibaca juga
sama Windsurf (sekarang Devin Desktop), Cline, Kiro, dan Antigravity. Di Claude Code, semuanya bisa
diinstall sekalian sebagai [plugin Claude Code](docs/INSTALLATION.md#claude-code-plugin).

[Pilihan instalasi](docs/INSTALLATION.md) · [Folder proyek dan shortcut](docs/COMPATIBILITY.md#where-each-agent-looks-for-skills)

## Contoh perubahan kecil di proyek yang udah ada

Begini satu permintaan bisa pakai dua skill. Ini contoh output aja, kata-kata agent kamu bakal beda.

```text
> add a double jump to my player

Detected Godot (project.godot). Loading godot-2d-movement for the controller
and platformer for jump feel.
```

```gdscript
extends CharacterBody2D

@export var speed := 220.0
@export var jump_velocity := -380.0
@export var max_jumps := 2

var _jumps_left := max_jumps

func _physics_process(delta: float) -> void:
    if not is_on_floor():
        velocity += get_gravity() * delta   # Godot 4.8 baseline
    else:
        _jumps_left = max_jumps

    if Input.is_action_just_pressed("ui_accept") and _jumps_left > 0:
        velocity.y = jump_velocity
        _jumps_left -= 1

    velocity.x = Input.get_axis("ui_left", "ui_right") * speed
    move_and_slide()
```

## Struktur repo

```
skills/        82 skill khusus, dikelompokin per engine / disiplin / genre / workflow
router/        skill router utama (+ references/)
docs/          standar penulisan, instalasi, kompatibilitas
evals/         tes routing dan hasilnya
templates/     template SKILL.md
scripts/       validate-skills.py, generate-site.py, dan tooling lain
tests/         regression test buat skill, contoh kode, tool, dan situs
```

<a id="contributing"></a>
## Ikut kontribusi

Kontribusimu diterima banget. Baca dulu [`CONTRIBUTING.md`](CONTRIBUTING.md) dan standar penulisan di
[`docs/SKILL-FORMAT.md`](docs/SKILL-FORMAT.md). Tiap skill wajib lolos validator dan
[checklist PR](CONTRIBUTING.md#pr-checklist-the-rubric) sebelum di-merge:

```bash
python scripts/validate-skills.py --strict
python scripts/run-trigger-evals.py --check
```

## Maintainer

[awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)
dibuat dan dirawat oleh [Abhishek Barali](https://github.com/AbhishekBarali).

## Lisensi

[Apache-2.0](LICENSE). Atribusi dan catatan merek dagang ada di [`NOTICE`](NOTICE).
