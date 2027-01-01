---
name: godot-resources
description: >
  Godot 4 data-driven design with custom Resources: class_name and @export fields, .tres files,
  shared references vs duplicate_deep(), uids and threaded loading. Use for items, stats or enemy
  configs as data, or when editing one enemy changes every enemy or a .tres stops loading. Not for
  save slots (`save-systems`) or the C# version (`godot-csharp`).
---

# Godot Resources (4.x)

Modelkan data game sebagai objek `Resource` yang disimpan sebagai `.tres`/`.res`, bagikan dengan
aman, dan load tanpa bikin frame nyendat. Targetnya **Godot 4.8** (lihat Version notes).

## Kapan dipakai

- Item, stat, config musuh, baris dialog, atau metadata level sebagai file data; subclass `Resource`
  custom; kode `ResourceLoader`/`ResourceSaver`.

**Kapan *nggak* dipakai:** struktur scene → `godot-nodes-scenes`; progress runtime player, slot, dan
migrasi → `save-systems`; C# → `godot-csharp`.

## Alur kerja

1. **Bikin subclass `Resource`** dengan `class_name` dan field `@export` bertipe (Pattern 1).
   `class_name` yang bikin editor bisa nawarin dia di "New Resource" dan sebagai tipe export.
2. **Bikin instance sebagai file teks `.tres`.** Bisa kamu tulis langsung (Pattern 2) ketimbang
   klik-klik lewat dock FileSystem dan Inspector; pakai binary `.res` cuma buat data generate yang
   besar.
3. **Rujuk resource dari node** dengan `@export var data: ItemResource` atau
   `@export var loot: Array[ItemResource]`, atau load lewat path di kode.
4. **Load** dengan `preload` (path konstan) atau `load` (path variabel); pakai
   `ResourceLoader.load_threaded_request` buat scene besar (lihat referensi).
5. **Duplikat sebelum mengubah** resource bersama saat runtime (Pattern 3); tiap node yang me-load
   path sama memegang objek yang sama.
6. **Cek sebelum selesai.**
   - Setelah nambah atau mindahin file `.tres`/`.gd`, jalankan
     `scripts/check_godot_project.py <project-dir>` dari skill `godot-nodes-scenes` buat nangkep
     path `ext_resource`, uid, dan id yang rusak. Benerin semua `ERROR`.
   - Buktikan datanya ke-load dan ke-copy dengan benar lewat test headless (Pattern 4):
     `godot --headless --path . --import` sekali di checkout baru (biar tipe `class_name`
     ter-resolve), lalu `godot --headless --path . --script res://tests/test_items.gd`, dan baca
     exit code-nya. Kalau nggak ada binary Godot (`godot`, `godot4`, atau `$GODOT_BIN`), minta user
     jalankan dua baris itu dan tempel output-nya.

## Patterns

### 1. Resource data custom

```gdscript
# res://items/item.gd
extends Resource
class_name ItemResource

@export var id: StringName = &""
@export var display_name: String = "Item"
@export_multiline var description: String = ""
@export var icon: Texture2D
@export var max_stack: int = 99
@export var value: int = 0
```

### 2. Item yang sama sebagai `.tres` tulisan tangan

```ini
[gd_resource type="Resource" script_class="ItemResource" format=3]

[ext_resource type="Script" path="res://items/item.gd" id="1_item"]

[resource]
script = ExtResource("1_item")
id = &"sword"
display_name = "Sword"
max_stack = 1
value = 50
```

Buang atribut `uid=`; Godot menambahkannya saat file itu disimpan berikutnya. Field yang nggak
ditulis tetap pakai default dari script.

### 3. Duplikat sebelum mengubah data bersama

```gdscript
func give_unique_copy(template: ItemResource) -> ItemResource:
    # true = deep: copies nested arrays/dictionaries and *embedded* sub-resources, but
    # sub-resources saved in their own .tres stay shared. Use
    # template.duplicate_deep(Resource.DEEP_DUPLICATE_ALL) to copy those as well.
    var copy: ItemResource = template.duplicate(true)
    copy.value += 5                # mutating the copy won't touch the template .tres
    return copy
```

### 4. Cek headless: file ke-load sebagai class-nya dan copy-nya independen

```gdscript
# res://tests/test_items.gd
extends SceneTree

func _initialize() -> void:
    var failed := 0
    var sword := load("res://items/sword.tres") as ItemResource
    if sword == null:
        failed += 1
        push_error("sword.tres did not load as ItemResource")
    else:
        var copy: ItemResource = sword.duplicate(true)
        copy.value += 1
        if copy.value == sword.value:
            failed += 1
            push_error("duplicate(true) shares state with the template")
    print("Results: %d failed" % failed)
    quit(1 if failed > 0 else 0)
```

## Gotchas

- **Resource dibagi lewat referensi.** Tiap `load()` pada satu path mengembalikan objek cache yang
  sama, jadi mengubahnya ngubah semua pemakai (dan menyimpan ulang menulis perubahan itu ke file).
  Duplikat buat state per instance, atau set `resource_local_to_scene = true` biar ada copy per
  instance scene.
- **Deep copy masih ngubah sub-resource aslinya** → `duplicate(true)` cuma nyalin sub-resource yang
  tertanam di file; yang disimpan sebagai `.tres` sendiri (mis. `stats.tres` bersama di dalam
  `goblin.tres`) tetap objek yang sama. Pakai `duplicate_deep(Resource.DEEP_DUPLICATE_ALL)` kalau
  itu juga harus disalin.
- **`class_name` wajib buat pemakaian di editor dan bertipe.** Tanpa itu class-nya nggak muncul di
  "New Resource" dan nggak bisa jadi tipe `@export`.
- **`class_name` "not declared" cuma di headless atau CI** → cache global class di `.godot/` belum
  ada di checkout baru. Jalankan `godot --headless --path . --import` dulu.
- **`res://` read-only di game yang udah di-export.** Tulis data runtime ke `user://`.
  `ResourceSaver.save` ke `res://` cuma jalan kalau dijalankan dari folder proyek.
- **Mindahin `.gd` atau `.tres` di luar editor merusak path `ext_resource`.** Pindahin sidecar `.uid`
  bareng script, lalu jalankan checker; uid yang masih ter-resolve bikin link-nya tetap jalan.
- **Node yang disimpan di Resource nggak ikut diserialisasi.** Resource nyimpan data; rujuk scene
  sebagai `PackedScene`, bukan instance node.
- **Referensi siklik** (A pegang B pegang A) bisa gagal disimpan atau di-load dengan bersih; jaga
  graph data tetap asiklik atau hubungkan lewat id.
- **`preload` vs `load`.** `preload` butuh path konstan dan di-load bareng script; `load` nerima path
  runtime. Cek `ResourceLoader.exists()` dulu buat file opsional.
- **Resource yang di-export bisa dibaca orang.** File `.tres` secara default dikonversi ke binary
  saat export (`editor/export/convert_text_resources_to_binary`), tapi apa pun di `.pck` bisa
  diekstrak, jadi jangan taruh secret di situ.

## References

- Baca `references/resource-patterns.md` kalau butuh threaded loading dengan progress,
  `resource_local_to_scene`, resource `@tool`, `ResourceFormatLoader`/`Saver` custom buat tipe file
  baru, penanganan uid, atau tata letak registry buat banyak file data.

## Related skills

- `godot-gdscript` buat anotasi `@export` yang mendefinisikan field resource.
- `godot-nodes-scenes` buat instancing scene vs berbagi data resource, dan checker-nya.
- `save-systems` buat menyimpan progress runtime (terpisah dari data statis).
- `godot-gdscript-headless-testing` biar test data tetap jalan di CI.
- `unity-scriptableobjects` buat pola padanannya di Unity.

## Version notes

[Migrasi Godot 4.8](https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.8.html)

`ClassDB.can_instantiate` mengabaikan global script class. Buat nemuin resource `class_name` yang
terdaftar, pakai `ProjectSettings.get_global_class_list()` dan cek path script-nya.

Terakhir diverifikasi: 2026-12-16 terhadap Godot 4.8-stable: catatan di bawah cocok dengan class
reference dan source 4.8, dan snippet GDScript-nya sudah dicek kompilasi di binary headless 4.8,
dengan error cuma untuk nama yang disediakan proyek kamu (cheat sheet API dicek nama per nama
terhadap class reference 4.8).

- `Resource.duplicate_deep()` dan `DEEP_DUPLICATE_ALL` ada sejak 4.5.
- File sidecar `.uid` buat script dan shader ada sejak 4.4; commit file-file itu.
- Format teks menulis `script_class` di header `[gd_resource]`; sejak 4.6 `load_steps` nggak lagi
  ditulis atau dibaca, jadi file lama yang masih punya itu tetap bisa di-load.

Sumber: [Resource @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/doc/classes/Resource.xml),
[resource_format_text.cpp @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/scene/resources/resource_format_text.cpp),
[Resources](https://docs.godotengine.org/en/stable/tutorials/scripting/resources.html),
[File paths in Godot projects](https://docs.godotengine.org/en/stable/tutorials/io/data_paths.html).
