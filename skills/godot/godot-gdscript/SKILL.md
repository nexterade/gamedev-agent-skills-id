---
name: godot-gdscript
description: >
  GDScript 2.0 for Godot 4: static typing, @export and @onready, await and coroutines, and
  porting 3.x code. Use for .gd parse errors ("Cannot infer the type"), a coroutine that never
  resumes, a null @onready variable or upgrade breakage. Not for signals (`godot-signals-groups`),
  scenes (`godot-nodes-scenes`), C# (`godot-csharp`) or CI tests
  (`godot-gdscript-headless-testing`).
---

# Godot GDScript (4.x)

Tulis GDScript bertipe yang bisa di-parse di versi Godot proyeknya dan berperilaku sesuai cara
engine menjadwalkannya, lalu buktikan tiap script bisa dikompilasi. Targetnya **Godot 4.8**; baca
`config/features` di `project.godot` dan biarkan proyek lama tetap di versinya sendiri.

## Alur kerja

1. **Samakan dengan versi dan setting proyek.** Cek `config/features` dan entri
   `debug/gdscript/warnings/*` apa pun di `project.godot`: warning yang diset jadi Error (2)
   bikin parse gagal, dan `inference_on_variant` secara default udah error.
2. **Default-nya pakai tipe.** Kasih anotasi di member, parameter, dan return; pakai `:=` cuma
   kalau sisi kanannya punya tipe statis (lihat Gotchas). Kode bertipe nangkep kesalahan saat
   parse dan jalannya lebih cepat.
3. **Taruh kode di callback yang tepat.** `_init()`: belum ada tree, belum ada child. `_ready()`:
   setelah child-child, cuma pas node pertama kali masuk tree (`request_ready()` mengaktifkannya
   lagi). `_physics_process()`: gerakan dan physics. `_process()`: visual dan UI.
4. **Tulis coroutine secara defensif.** Apa pun setelah `await` bisa jalan beberapa frame
   kemudian, atau nggak jalan sama sekali.
5. **Verifikasi sebelum selesai** (path relatif terhadap folder skill ini):
   - Di checkout baru, import dulu: `godot --headless --path <project> --import`.
   - Jalankan `godot --headless --path <project> --script <this skill>/assets/check_scripts_compile.gd`.
     Script itu me-load semua `.gd` dengan autoload dan tipe `class_name` terdaftar; exit 1
     menampilkan tiap file `BROKEN` di bawah parse error dan nomor baris dari engine. Benerin error
     pertama di sebuah file dulu; error berikutnya sering cuma efek turunan.
   - Jalankan main scene sebentar dan baca log-nya, karena Godot keluar dengan 0 walaupun ada
     runtime error: `godot --headless --path <project> --quit-after 300 > run.log 2>&1`, lalu
     `grep -nE "SCRIPT ERROR|^ERROR:" run.log`.
   - Untuk perilaku, tulis test pakai `godot-gdscript-headless-testing`. Kalau `godot-nodes-scenes`
     terpasang, `python3 ../godot-nodes-scenes/scripts/check_godot_project.py <project>` bisa
     nangkep path `preload()`/`load()` yang rusak.

## Patterns

### 1. Script node bertipe

```gdscript
class_name Spinner
extends Node2D

@export var speed_deg: float = 90.0
@export_range(0.0, 10.0, 0.5) var wobble := 2.0
@onready var sprite: Sprite2D = $Sprite2D   # resolved just before _ready()

func _ready() -> void:
    sprite.modulate = Color.AQUA

func _process(delta: float) -> void:
    rotation_degrees += speed_deg * delta
```

### 2. Kasih tipe ke nilai yang balik sebagai Variant

```gdscript
var scores: Dictionary[String, int] = {}      # typed dictionary, 4.4+

func best(name: String) -> int:
    var s: int = scores.get(name, 0)          # get() returns Variant: annotate, don't :=
    return s

func label_text() -> String:
    var label := get_node_or_null("UI/Score") as Label   # returns Node: cast to type it
    return label.text if label else ""
```

### 3. Coroutine yang aman walau node-nya di-free

```gdscript
func flash() -> void:
    modulate = Color.RED
    await get_tree().create_timer(0.2).timeout
    if not is_inside_tree():
        return          # removed while we waited (a freed node never gets here at all)
    modulate = Color.WHITE
```

## Gotchas

- **`Cannot infer the type of "x" variable because the value doesn't have a set type`** → `:=`
  dapet Variant: return dari fungsi tanpa tipe, subscript `Dictionary`/`Array` tanpa tipe, atau
  member dari nilai yang tipenya base class (`get_node("X").position`, karena `get_node()`
  mengembalikan `Node`). Tulis tipenya (`var p: Vector2 = ...`) atau cast pakai `as`.
- **`The variable type is being inferred from a Variant value`** → `max()`, `min()`, `clamp()`,
  dan `abs()` mengembalikan Variant, dan warning ini secara default error. Pakai `maxi`, `maxf`,
  `clampf`, `absf`, dan kawan-kawan.
- **Kode setelah `await` nggak pernah jalan, tanpa error** → objek yang emit signal-nya keburu
  di-free (node `Timer`, musuh), atau node yang lagi nunggu itu sendiri di-free. Coroutine-nya
  dibuang diam-diam, jadi cleanup dan `quit()` setelahnya nggak pernah kejadian. Buat delay, await
  `SceneTreeTimer` dan cek validitas setelah bangun (Pattern 3).
- **`Identifier "X" not declared in the current scope` di clone baru atau di CI** → cache
  `class_name` di `.godot/` belum ada. Jalankan `--import` sekali.
- **`--check-only` melaporkan `Identifier not found: SomeAutoload`** → `--check-only` mem-parse
  satu file tanpa mendaftarkan autoload, jadi script apa pun yang menyebut autoload bakal gagal.
  Pakai cek kompilasi bawaan aja.
- **`Not all code paths return a value` setelah upgrade ke 4.7** → override sekarang mewarisi
  return type method parent walaupun nggak dideklarasikan. Return di semua path.
- **Setter berhenti jalan setelah upgrade ke 4.7** → assign satu elemen dari properti packed array
  (`points[0] = v`) nggak lagi manggil setter properti itu. Assign ulang seluruh array-nya.
- **Variabel `@onready` null** → node path-nya salah, atau kode jalan sebelum `_ready()` (misalnya
  dari `_init()` atau setter saat scene di-load). Pakai `%UniqueName` buat node yang dalam.
- **`5 / 2 == 2`** → pembagian integer dipotong; tulis `5 / 2.0` atau `float(a) / b`.
- **Script 3.x nggak bisa di-parse** → `export`, `onready`, `tool`, dan `yield(obj, "sig")` jadi
  `@export`, `@onready`, `@tool`, dan `await obj.sig`; `setget` jadi blok `set`/`get`. Perubahan
  `connect()` buat signal ada di `godot-signals-groups`.

## References

- Baca `references/annotations-and-typing.md` buat varian `@export_*` yang umum, anotasi lain
  (`@tool`, `@icon`, `@rpc`, `@warning_ignore`, `@export_tool_button`, `@export_storage`,
  `@abstract`), typed collection, dan urutan lifecycle lengkap.
- `assets/check_scripts_compile.gd` adalah cek kompilasi yang dipakai di langkah 5.

## Related skills

- `godot-signals-groups`: signal, Callable, dan group.
- `godot-nodes-scenes`: scene tree, instancing, autoload, dan node path.
- `godot-resources`: class `Resource` custom dengan `class_name`.
- `godot-gdscript-headless-testing`: test runner dan CI.
- `godot-csharp`: engine yang sama lewat C#.

## Version notes

[Migrasi Godot 4.8](https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.8.html)

Sebuah script nggak bisa mewarisi salah satu inner class-nya sendiri. Pindahin base yang dipakai
bareng ke script terpisah sebelum di-extend.

Terakhir diverifikasi: 2026-12-16 di Godot 4.8-stable: `assets/check_scripts_compile.gd` lolos test
headless repo, snippet GDScript-nya sudah dicek kompilasi di binary headless 4.8, dengan error cuma
untuk nama yang disediakan proyek kamu, dan catatan migrasi di atas cocok dengan halaman upgrade 4.8.

- Typed dictionary ada sejak 4.4; class dan method `@abstract` sejak 4.5.
- Perubahan perilaku 4.7: override mewarisi return type, dan penulisan elemen packed array nggak
  lagi manggil setter properti.
- Sumber: [Godot releases](https://github.com/godotengine/godot/releases),
  [Upgrading to Godot 4.7](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.7.html),
  [Static typing in GDScript](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/static_typing.html),
  [GDScript warning settings](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/warning_system.html).
