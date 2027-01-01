# Template GDD

Salin ini ke `GDD.md` di folder docs. GDD adalah game secara utuh dalam sekitar satu halaman: kenapa ada, rasanya seperti apa, dan peta fiturnya. Aturan dan angka sebuah fitur tempatnya di `design.md` fitur itu; GDD ngasih ringkasan satu baris dan link.

Pertahankan heading `Feature index`, `Decisions`, dan `Change log` persis seperti tertulis: link header menunjuk ke situ. Tambahkan `· [Architecture](ARCHITECTURE.md)` ke header cuma setelah file itu ada. Buang baris ringkasan atau section opsional yang belum relevan, tanpa catatan. Teks *miring* itu panduan; jangan disalin.

~~~markdown
# <Title> — Game Design Document

**Version:** 0.1 · **Updated:** <YYYY-MM-DD> · [Features](#feature-index) · [Decisions](#decisions) · [Change log](#change-log)

## Summary
<2–4 sentences: who the player is, what they do, what makes it fun, how a run or game ends.>

| | |
|---|---|
| Genre and camera | |
| Audience | <age, skill, casual or core> |
| Platforms and input | |
| Session | <one run or level, total playtime> |
| Engine | <one line; mark [ASSUMPTION] if not chosen> |
| Scope | <jam / prototype / small release, deadline> |
| References | <games this feels like, and what's taken from each> |

## Pillars
*3 to 5. A pillar is a short bold statement plus one sentence on the choices it settles. Pillars end design arguments, so a pillar nobody could disagree with ("fun gameplay") is not one.*
1. **<Pillar>.** <What it makes you choose, and what it rules out.>

## Core loop
```
<action → reward → growth → harder challenge → back>
```
- **Seconds:** *(the moment-to-moment features, linked)*
- **Minutes:** *(recurring events)*
- **Session and between sessions:**

## Feature index
*One row per feature; this table is the map of the game and the checker keeps it in step with features/. A row links its design.md once that exists.*

| Feature | Status | Scope | Summary | Docs |
|---|---|---|---|---|
| Lane movement | implemented | MVP | Swipe between 3 lanes; jump and duck | [design](features/lane-movement/design.md) |
| Combo | designed | MVP | Stunts fill a meter for a ×1–×5 multiplier; a hit resets it | [design](features/combo/design.md) |
| Leaderboard | idea | later | Weekly distance board | — |

## Milestones
*Each ends in something playable. M1 is usually a greybox of the core loop.*
1. **M1, greybox core loop:** <features> · done when: <a checkable statement>

## Decisions
*IDs run in sequence and are never reused; a superseded decision stays, marked "→ superseded by D-n".*

| ID | Date | Decision | Alternatives considered | Why | Affects |
|---|---|---|---|---|---|
| D-001 | <date> | | | | |

## Open questions
- **Assumptions to confirm:** *(every [ASSUMPTION] in the GDD)*
- **Risks:** *(design "is X fun?", tech, scope; each with how you'll find out)*

## Change log
**0.1 (<date>):** first draft.
~~~

## Section opsional

Tambahkan ini ke GDD, setelah Milestones, kalau game-nya butuh:

- **Layar dan alur:** `Boot → Title → Game ⇄ Pause → Results → Title`, dengan satu baris per layar yang di-link ke fitur pemiliknya.
- **Arahan:** aturan yang diikuti semua fitur, masing-masing satu paragraf pendek, cuma untuk yang udah diputuskan: tone dan narasi, art (gaya, palet, keterbacaan bahaya dan aman), audio, game feel (rasanya kena hit, dapat hadiah, dan gagal), aksesibilitas dan lokalisasi.
- **Acceptance level game:** cuma kriteria yang melintasi fitur ("pemain baru menyelesaikan satu run di bawah 60 s tanpa baca teks"; "60 fps di <device>").

Baris change log tetap satu baris per versi, detailnya di dokumen yang di-link: `**0.2 (<date>):** combo designed ([combo](features/combo/design.md)); D-003 logged.`
