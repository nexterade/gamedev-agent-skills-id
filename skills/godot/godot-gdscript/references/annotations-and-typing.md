# Referensi anotasi & typing GDScript (Godot 4.x)

Pendamping mendalam buat `godot-gdscript`. Semua anotasi diawali `@` di GDScript 2.0.

## Anotasi export yang umum

```gdscript
@export var title: String = "Level 1"
@export var enabled := true
@export_range(0, 100, 1) var percent: int = 50          # min, max, step
@export_range(0.0, 1.0, 0.01, "or_greater") var gain := 1.0
@export_enum("Idle", "Walk", "Run") var state: int       # int-backed dropdown
@export_enum("Sword", "Bow") var weapon: String          # string-backed dropdown
@export_flags("Fire", "Water", "Earth") var resist: int  # bitmask
@export_file("*.json") var data_path: String             # file picker
@export_dir var folder: String
@export_multiline var description: String                 # multi-line text box
@export_color_no_alpha var tint: Color
@export_node_path("Camera2D") var cam_path: NodePath
@export_group("Movement")                                 # groups Inspector fields
@export var speed := 200.0
@export_subgroup("Air")
@export var air_control := 0.4
```

Tersedia juga: `@export_category`, `@export_placeholder`, `@export_exp_easing`,
`@export_global_file`/`@export_global_dir`, `@export_file_path`, `@export_flags_2d_physics` (dan
varian layer-flag lainnya), `@export_custom`.

Export typed array berisi resource (mantap buat desain data-driven):

```gdscript
@export var waves: Array[PackedScene] = []
@export var loot: Array[ItemResource] = []
```

## Anotasi lain

- `@onready var x = $Child` — di-assign tepat sebelum `_ready()` (masih null di `_enter_tree()`).
- `@tool` — jalankan script di editor (di paling atas file). Lindungi kode khusus editor dengan
  `if Engine.is_editor_hint():`.
- `@icon("res://icon.svg")` — ikon Inspector custom buat tipe `class_name`.
- `@rpc("any_peer", "call_local", "reliable")` — tandai method jaringan (lihat
  `godot-multiplayer`).
- `@warning_ignore("unused_variable")` — bungkam warning parser tertentu.
- `@static_unload` — izinkan static variable milik script di-unload.
- `@export_tool_button("Rebuild") var rebuild_action := rebuild` — tombol di Inspector yang
  manggil `Callable` (4.4+; script-nya juga harus `@tool`).
- `@export_storage var cache: Array` — ikut disimpan bareng scene/resource tapi disembunyikan dari
  Inspector.
- `@abstract` (4.5+) — di class (sebelum `class_name`) artinya nggak bisa di-instantiate; di method
  tanpa body, tiap subclass konkret wajib mengimplementasikannya.

## Detail static typing

```gdscript
var a: int = 3                 # explicit type
var b := 3                     # inferred int via :=
var c: float                   # typed, defaults to 0.0
var nodes: Array[Node2D] = []  # typed array (element type enforced)
var scores: Dictionary[String, int] = {}  # typed dictionary (Godot 4.4+)
var any_data: Dictionary = {}  # untyped: keys and values can be anything

func clamp_hp(hp: int) -> int:
    return clampi(hp, 0, 100)  # clampi/clampf are typed variants

func best_score(name: String) -> int:
    var s: int = scores.get(name, 0)  # get() returns Variant even on a typed dictionary,
    return s                          # so `var s := scores.get(...)` fails to parse
```

Kode bertipe lebih cepat karena VM bisa melewati cek tipe saat runtime, dan editor bisa autocomplete
serta menandai ketidakcocokan sebelum kamu jalankan.

## Callback lifecycle (urutan)

1. `_init()` — objek dibuat (belum ada tree, child belum ter-resolve).
2. `_enter_tree()` — node ditambahkan ke tree (child mungkin belum siap).
3. `_ready()` — node dan semua child sudah ada di tree (jalan sekali). Variabel `@onready` di-assign
   tepat sebelum ini.
4. `_physics_process(delta)` — tiap physics tick tetap (default 60 Hz); satu frame menjalankan tick
   yang jatuh tempo sebelum `_process`.
5. `_process(delta)` — tiap frame yang di-render (lewati dengan `set_process(false)`).
6. `_exit_tree()` — node dikeluarkan dari tree.
7. `_notification(what)` — penampung level rendah (mis. `NOTIFICATION_WM_CLOSE_REQUEST`).

## Idiom

- Utamakan `is_instance_valid(node)` sebelum nyentuh node yang mungkin udah di-free.
- Pakai `queue_free()` (deferred) ketimbang `free()` buat hapus node dengan aman di tengah frame.
- `match` itu switch-nya GDScript: mendukung nilai, array `[1, var x]`, dan default `_`.
- Format string: `"%s scored %d" % [name, score]`.
- Pakai `assert(cond, "msg")` buat invariant khusus debug (dibuang di release build).
