# Template fitur

Satu folder per fitur, `features/<slug>/` di folder docs. `design.md` datang duluan dan sering jadi satu-satunya yang dimiliki fitur. `implementation.md` dan `testing.md` ditambahkan saat fitur pertama kali punya kode (atau saat user minta). Teks *miring* itu panduan; jangan disalin. Buang section yang nggak relevan.

- `references/design.md`(#designmd-catatan-fitur)
- `references/implementation.md`(#implementationmd-begitu-kode-ada)
- `references/testing.md`(#testingmd-begitu-kode-ada)

## design.md: catatan fitur

*Menggambarkan desain **saat ini**; edit di tempat dan simpan masa lalu di History. File ini pemilik angka fitur; dokumen lain menyebut namanya atau mengetesnya, nggak pernah menyalinnya. Pertahankan `**Status:** <status>` di header persis dalam bentuk ini: checker membacanya dan membandingkannya dengan index GDD. Catatan fitur kecil itu 15 sampai 30 baris.*

~~~markdown
# <Feature name>

**Status:** designed · **Updated:** <YYYY-MM-DD> · [GDD](../../GDD.md)

<One paragraph: what the player does and feels, and how it changes play. Name the pillar it serves.>

## Rules
*Numbered, precise, testable: what triggers what, in what order, and what can't happen.*
1. …

## Numbers
| Name | Value | Unit | What to watch in playtests |
|---|---|---|---|

## Edge cases
- *(pause, death mid-effect, stacking, max values, quitting mid-feature, input spam)*

## Open questions
- [ASSUMPTION] …

## History
- <YYYY-MM-DD>: designed.
~~~

Tambahkan section ini cuma kalau fiturnya butuh: **Interactions** (tabel fitur lain yang disentuh, dengan link), **Feel and UI** (feedback per event, HUD, onboarding), **Non-goals** (yang sengaja nggak dilakukan). Kalau `implementation.md` dan `testing.md` udah ada, tambahkan `· [Implementation](implementation.md) · [Testing](testing.md)` ke header.

## implementation.md: begitu kode ada

*Menggambarkan **kode apa adanya**: baca, lalu pakai path, nama, dan konstanta asli. Struktur bersama ada di ARCHITECTURE.md; link ke situ, jangan dijelaskan ulang. Kalau user mau rencana sebelum kode, awali Approach dengan "**Plan, no code yet.**" dan tulis ulang saat kodenya mendarat.*

~~~markdown
# <Feature name>: implementation

**Updated:** <YYYY-MM-DD> · [Design](design.md) · [Testing](testing.md)

## Approach
<A few sentences: the shape of the solution and why. Name a rejected approach if it was a real option.>

## Code map
| File / module | Role in this feature |
|---|---|
| `src/systems/combo.ts` | meter and multiplier state |

## Data and config
- **Config constants:** *(name → the design.md number it holds, e.g. `COMBO_MAX_MULT` = max multiplier)*
- **Persistence:** *(what is saved and the save version, or "none")*

## Deviations from design
*Where the code differs from design.md and why. Each one either updates design.md (and logs a decision) or is a bug to fix. Empty means the code matches the design.*

## History
- <YYYY-MM-DD>: implemented in <commit>.
~~~

Tambahkan kalau penting: **Flow** (event yang dipancarkan dan dikonsumsi, urutan update, diagram state), **Performance** (biaya per frame, pooling, ukuran aset), **Risks and TODO**.

## testing.md: begitu kode ada

*Tiap kriteria dipetakan ke aturan atau angka di design.md dan diakhiri buktinya, atau alasan kenapa belum ada (proof annotations di `references/doc-rules.md`). Yang belum dicentang artinya belum terbukti, dan itu informasi berguna.*

~~~markdown
# <Feature name>: testing

**Updated:** <YYYY-MM-DD> · [Design](design.md) · [Implementation](implementation.md)

## Acceptance criteria
- [x] <Checkable statement, worded as narrowly as its proof>. *(`tests/<file>.test.ts` › <suite>)*
- [x] <Statement>. *(manual check <date>: <device or browser>, <anything stubbed>)*
- [ ] <The part not proven yet>. *(not proven: <no test / the test checks less / needs a device>)*

Covered in [<other feature>](../<slug>/testing.md): <a rule whose criterion lives there>.

## Playtest checks
1. *(steps a person runs, with the expected result and the device)*

## History
- <YYYY-MM-DD>: criteria written.
~~~

Tambahkan kalau penting: **Metrics to watch** (yang diukur saat playtest untuk nyetel angka, misalnya "rata-rata multiplier di 800 m, target ×1.5–2") dan **Regression risks** (fitur yang bisa rusak gara-gara ini, dan tes yang menjaganya).
