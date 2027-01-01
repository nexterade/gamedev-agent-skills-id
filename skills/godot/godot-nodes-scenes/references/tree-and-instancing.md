# Referensi scene tree & instancing (Godot 4.x)

Pendamping mendalam buat `godot-nodes-scenes`.

## Node path

- `$Child`, `$Child/Grandchild` — sintaks singkat path relatif buat `get_node(...)`.
- `$"Node With Spaces"` — kasih kutip buat path yang mengandung spasi atau diawali angka.
- `%UniqueName` — node yang unik di scene. Tandai node "Access as Unique Name" di editor;
  referensinya tahan perubahan hierarki dalam scene/owner yang sama. Tetap pakai nama node, jadi
  update referensinya kalau nama itu berubah.
- `get_node("../Sibling")` — `..` naik ke parent.
- `get_tree().root` — `Window` di paling atas; scene yang aktif adalah `get_tree().current_scene`.

## Loading dan instancing

```gdscript
const SCENE := preload("res://enemy.tscn")   # constant path, loaded with the script
var dynamic := load(path_variable)            # runtime path, may be a variable

var e := SCENE.instantiate()                  # PackedScene -> Node
add_child(e)                                  # enters tree, _ready() fires
# To instance with the editor state of exported sub-resources, instantiate() is enough.
```

Flag `instantiate()`: `PackedScene.GEN_EDIT_STATE_DISABLED` (default, runtime) vs
`GEN_EDIT_STATE_INSTANCE`/`GEN_EDIT_STATE_MAIN` (khusus tooling editor).

## Ownership saat nyimpan scene dari kode

Buat bangun scene lewat kode lalu menyimpannya, tiap node yang mau ikut diserialisasi harus punya
`owner` yang diset ke root scene:

```gdscript
func save_built_scene() -> void:
    var root := Node2D.new()
    var child := Sprite2D.new()
    root.add_child(child)
    child.owner = root                 # without this, child is NOT saved
    var packed := PackedScene.new()
    packed.pack(root)
    ResourceSaver.save(packed, "res://generated.tscn")
```

## Scene inheritance

Di editor, "New Inherited Scene" dari `.tscn` dasar bikin child scene yang mewarisi node milik base
dan bisa meng-override properti atau menambah node. Berguna buat varian musuh yang punya base sama.
Perubahan di base ikut nyebar ke scene turunannya.

## Group vs unique name vs autoload

- **Unique name (`%`)** — merujuk node tertentu *di dalam scene yang sama*.
- **Group** — tandai banyak node dan bertindak ke semuanya; lihat `godot-signals-groups`.
- **Autoload** — satu instance global yang bisa diakses lewat nama di semua scene; pakai buat
  layanan dan state lintas scene, bukan buat node per level.

## Freeing dan validitas

```gdscript
node.queue_free()                 # safe: deletes at end of current frame
if is_instance_valid(node):       # guard against use-after-free
    node.do_something()
node.free()                       # immediate; only when you control the timing
```

`get_child_count()`, `get_children()`, `move_child(node, idx)`, dan `reparent(new_parent)` (4.x)
mengatur struktur tree saat runtime. `reparent` secara default mempertahankan global transform.

## Deferred call

Saat menambah/menghapus node di callback physics atau signal handler, tunda (defer) biar nggak kena
error "flushing queries":

```gdscript
add_child.call_deferred(instance)
node.queue_free()                 # already deferred
```
