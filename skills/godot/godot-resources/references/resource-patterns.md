# Referensi pola resource (Godot 4.x)

Pendamping mendalam buat `godot-resources`.

## Format file

- `.tres` — resource teks. Bisa dibaca manusia, enak di-merge/diff di version control. Default buat
  data tulisan tangan.
- `.res` — resource binary. Lebih kecil dan lebih cepat di-load; pakai buat data besar/hasil generate.
- Konversi dengan menyimpan ulang pakai ekstensi yang diinginkan lewat `ResourceSaver.save`.

## Threaded (background) loading

Hindari frame nyendat saat me-load scene/aset besar:

```gdscript
const PATH := "res://levels/big_level.tscn"

func begin_load() -> void:
    ResourceLoader.load_threaded_request(PATH)

func _process(_delta: float) -> void:
    var progress := []
    match ResourceLoader.load_threaded_get_status(PATH, progress):
        ResourceLoader.THREAD_LOAD_IN_PROGRESS:
            update_bar(progress[0])           # 0.0–1.0
        ResourceLoader.THREAD_LOAD_LOADED:
            set_process(false)                # after load_threaded_get the status
            var res := ResourceLoader.load_threaded_get(PATH)  # turns INVALID_RESOURCE
            _on_loaded(res)
        ResourceLoader.THREAD_LOAD_FAILED, ResourceLoader.THREAD_LOAD_INVALID_RESOURCE:
            set_process(false)
            push_error("Load failed")
```

## resource_local_to_scene

Secara default sebuah `.tres` dipakai bersama oleh semua scene yang merujuknya. Centang **Local to
Scene** (atau set `resource_local_to_scene = true`) biar tiap instance scene dapet copy sendiri saat
load — berguna buat material/state per instance tanpa `duplicate()` manual.

## Resource @tool

Tambahkan `@tool` di script Resource buat menjalankan setup di editor (mis. validasi field, turunkan
nilai). Lindungi dengan `Engine.is_editor_hint()` di tempat yang perlu. Gabungkan dengan
`@export_tool_button` (4.4+) atau plugin custom inspector buat aksi di editor.

## ResourceFormatLoader / Saver custom

Buat me-load format file non-Godot sebagai Resource (mis. format teks custom `.deck`), daftarkan
`ResourceFormatLoader` (dan opsional `ResourceFormatSaver`) lalu tambahkan dengan
`ResourceLoader.add_resource_format_loader(loader)`. Override `_get_recognized_extensions`,
`_handles_type`, `_get_resource_type`, dan `_load`. Dengan begitu `load("res://x.deck")`
mengembalikan tipe resource kamu.

## Resource UID

Godot 4 memberi tiap resource UID yang stabil (`uid://...`). Scene bisa merujuk lewat UID, jadi
mindahin/ganti nama file nggak merusak link. Ambil UID lewat `ResourceUID`. Aset hasil import
menyimpan UID-nya di file `.import`; sejak 4.4, script dan shader punya sidecar `<file>.uid` (mis.
`player.gd.uid`). **Commit file `.uid`** (jangan pernah masukin `*.uid` ke `.gitignore`) dan pindahin
bareng file-nya kalau mindahin di luar editor. Lebih baik biarkan editor yang ngurus UID; hindari
ngedit file `.uid` manual.

## Tips desain data-driven

- Jaga resource tetap **data murni**; taruh perilaku di node/sistem yang membacanya. Ini bikin data
  bisa di-hot-swap dan dites.
- Pakai `StringName` (`&"id"`) buat identifier/key — perbandingannya lebih cepat dari `String`.
- Modelkan registry (semua item, semua musuh) sebagai `Array[YourResource]` yang di-export di
  autoload, atau folder berisi file `.tres` yang di-load saat startup.
- Typed export array (`@export var loot: Array[ItemResource]`) memaksa tipe elemen di Inspector dan
  mencegah salah drag tipe resource.

## API umum

```gdscript
res.duplicate(deep := false)      # copy; deep copies arrays/dicts + embedded sub-resources
res.duplicate_deep(Resource.DEEP_DUPLICATE_ALL)  # also copies sub-resources saved to files
res.take_over_path("res://x.tres")
res.resource_path                 # where it loaded from ("" if in-memory)
ResourceLoader.exists(path, type_hint := "")
ResourceLoader.load(path, type_hint := "", cache_mode := CACHE_MODE_REUSE)
ResourceSaver.save(res, path, flags := 0)   # FLAG_COMPRESS, FLAG_BUNDLE_RESOURCES, ...
```
