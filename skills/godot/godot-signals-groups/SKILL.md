---
name: godot-signals-groups
description: >
  Godot 4 signals and node groups: typed signals, connect() with Callables, one-shot and
  deferred connections, event-bus autoloads and call_group broadcasts. Use when nodes must talk
  without hard references, a handler fires twice or never, or the log says "already connected".
  Not for GDScript syntax (`godot-gdscript`) or autoload setup (`godot-nodes-scenes`).
---

# Godot Signals & Groups (4.x)

Lepas ketergantungan antar node pakai signal dan bertindak ke banyak node sekaligus pakai group,
ketimbang meng-hard-code referensi antar scene. Targetnya **Godot 4.8** (lihat Version notes).

## Kapan dipakai

- Sebuah node harus ngumumin "ada yang terjadi" (player mati, item diambil, wave selesai) tanpa
  memegang referensi ke pendengarnya.
- Satu kategori node butuh satu pemanggilan ("pause semua musuh", "save semua checkpoint").

**Kapan *nggak* dipakai:** sintaks GDScript umum → `godot-gdscript`; struktur scene dan registrasi
autoload → `godot-nodes-scenes`.

## Alur kerja

1. **Tentukan arahnya.** Child atau sub-scene *emit* ke atas; parent yang *connect*. Child tetap bisa
   dipakai ulang dan nggak peduli siapa yang dengar. Manggil ke bawah ke child milik sendiri itu
   method call biasa, bukan signal.
2. **Deklarasikan signal bertipe** di emitter dan `emit()` persis argumen yang dideklarasikan.
3. **Connect pakai Callable** (`sig.connect(_on_sig)`). Pakai `CONNECT_ONE_SHOT` buat sekali tembak
   dan `bind()` buat nambah konteks.
4. **Koneksi dan group dari editor itu teks biasa di `.tscn`**, jadi bisa kamu baca dan tulis tanpa
   dock Node:

   ```ini
   [node name="Goblin" type="CharacterBody2D" parent="Enemies" groups=["enemies"]]

   [connection signal="pressed" from="UI/StartButton" to="." method="_on_start_pressed"]
   ```

   `from`/`to` adalah path relatif terhadap root scene, dan `method`-nya harus ada di script node
   `to`.
5. **Pakai group buat broadcast**: `add_to_group()`, lalu `get_tree().call_group(...)` atau iterasi
   `get_nodes_in_group(...)`.
6. **Buat event lintas scene, taruh signal di autoload** (event bus, lihat referensi).
7. **Cek sebelum selesai.**
   - Kalau kamu ngedit koneksi `.tscn`, jalankan `scripts/check_godot_project.py <project-dir>` dari
     skill `godot-nodes-scenes`; dia melaporkan entri `[connection]` yang node `from`/`to`-nya nggak
     ada. Dia nggak ngecek nama method, dan Godot juga nggak melaporkan method yang hilang (lihat
     Gotchas).
   - Buktikan wiring-nya saat runtime dengan test headless (Pattern 4), atau smoke-run scene-nya
     dan grep log:

     ```bash
     godot --headless --path . --fixed-fps 60 --quit-after 300 --scene res://level.tscn > run.log 2>&1
     grep -nE "^ *(SCRIPT ERROR|ERROR):" run.log   # signal errors print as ERROR: lines
     ```

     Lacak satu emission, receiver, dan efeknya. Reload scene dan cek jumlahnya. Koneksi dobel dan
     listener basi sering baru muncul di run kedua.

## Patterns

### 1. Emit ke atas, connect dari parent

```gdscript
# coin.gd (reusable pickup; knows nothing about the player or HUD)
extends Area2D
signal collected(value: int)

func _ready() -> void:
    body_entered.connect(_on_body_entered)

func _on_body_entered(body: Node2D) -> void:
    if body.is_in_group("player"):
        collected.emit(10)
        queue_free()
```

```gdscript
# level.gd (the parent wires coins to game state)
func _ready() -> void:
    for coin in get_tree().get_nodes_in_group("coins"):
        coin.collected.connect(_on_coin_collected)

func _on_coin_collected(value: int) -> void:
    GameState.add_score(value)
```

### 2. One-shot dan argumen yang di-bind

```gdscript
func _ready() -> void:
    $Door.opened.connect(_on_door_opened, CONNECT_ONE_SHOT)   # auto-disconnects
    # bind() appends its arguments after the signal's own arguments.
    $RedButton.pressed.connect(_on_button.bind("red"))

func _on_button(color: String) -> void:
    print("Pressed the %s button" % color)
```

### 3. Group: broadcast ke banyak node

```gdscript
func pause_all_enemies() -> void:
    get_tree().call_group("enemies", "set_paused", true)   # skips nodes without the method
```

### 4. Test headless: signal sampai ke handler-nya sekali

```gdscript
# res://tests/test_signals.gd
extends SceneTree

func _initialize() -> void:
    var level: Node = load("res://level.tscn").instantiate()
    root.add_child(level)                          # parent _ready() connects the coins
    await process_frame
    var coin: Node = get_first_node_in_group("coins")
    var failed := 0
    if coin == null or coin.collected.get_connections().size() != 1:
        failed += 1
        push_error("coin.collected should have exactly one connection")
    print("Results: %d failed" % failed)
    quit(1 if failed > 0 else 0)
```

Jalankan dengan `godot --headless --path . --script res://tests/test_signals.gd` dan baca exit
code-nya. Buat ngecek efek handler, emit signal di test dan assert state yang seharusnya berubah.

## Gotchas

- **Signature connect 3.x udah nggak ada.** `connect("died", self, "_on_died")` →
  `died.connect(_on_died)`. `Object.connect("died", Callable(self, "_on_died"))` masih jalan; bentuk
  string nama method nggak. Utamakan `died.emit()` ketimbang `emit_signal("died")`: nama signal yang
  typo jadi parse error, bukan runtime error.
- **Connect method yang sama dua kali** nge-print "Signal '...' is already connected to given
  callable" dan cuma nyimpan satu koneksi. Lambda baru tiap kali adalah Callable yang *beda*, jadi
  numpuk diam-diam dan handler jalan sekali per connect. Simpan lambda di variabel, atau lindungi
  dengan `if not sig.is_connected(cb):`.
- **Lambda bisa hidup lebih lama dari node yang di-capture.** Godot menghapus koneksi saat emitter
  atau owner Callable di-free, tapi lambda itu milik script yang bikin dia; lambda yang meng-capture
  node yang belakangan di-free bakal terus jalan dan error. Connect method milik listener, atau
  disconnect sendiri lambda yang kamu simpan.
- **Argumen nggak cocok baru gagal saat emit.** `emit()` nggak memvalidasi argumen terhadap
  deklarasi `signal`; handler dengan jumlah beda mencatat "Error calling from signal ... Method
  expected N argument(s)". Deklarasikan parameter bertipe dan emit persis itu.
- **Group itu global di SceneTree**, bukan per scene. Dua level yang pakai nama group sama berbagi
  anggota; kasih namespace di namanya kalau itu penting.
- **`call_group` diam-diam ngelewatin node yang nggak punya method-nya**, jadi typo gagal tanpa
  suara. Utamakan signal bertipe kalau kontraknya penting.
- **`[connection]` ke method yang nggak ada gagal diam-diam**: scene ke-load, koneksinya dibuat, dan
  emit nggak nge-print error, jadi checker maupun smoke run nggak bakal lihat. Cek tiap `method=`
  terhadap `func` di script node `to`, atau assert di test headless bahwa nggak ada node di scene
  yang di-instance punya koneksi masuk yang mati: untuk tiap `n` di
  `[scene] + scene.find_children("*", "", true, false)`, hitung tiap `c` di
  `n.get_incoming_connections()` yang `not c.callable.is_valid()`.
- **Handler yang ngubah tree saat physics** (error "flushing queries") → connect dengan
  `CONNECT_DEFERRED` atau `call_deferred` perubahannya.

## References

- Baca `references/signal-patterns.md` kalau butuh semua flag koneksi, `unbind()`, await signal
  dengan timeout, disconnect yang aman dan umur lambda, API group lengkap, event bus autoload, atau
  keputusan signal vs direct call.

## Related skills

- `godot-gdscript` buat sintaks signal dan `await`.
- `godot-nodes-scenes` buat autoload yang dipakai sebagai event bus global, dan checker-nya.
- `godot-gdscript-headless-testing` biar Pattern 4 tetap jalan di CI.
- `game-ai` buat state machine yang menggerakkan dan mengonsumsi event-event ini.

## Version notes

Terakhir diverifikasi: 2026-12-16 terhadap Godot 4.8-stable: snippet GDScript-nya sudah dicek
kompilasi di binary headless 4.8, dengan error cuma untuk nama yang disediakan proyek kamu, termasuk
helper timeout, dan pesan-pesan di bawah cocok dengan source 4.8.

- Variadic rest parameter (`..._args`), yang dipakai helper timeout di referensi, ada sejak
  GDScript 4.5.
- Pesan "already connected" dan "Method expected N argument(s)" cocok dengan `object.cpp` dan
  `variant.cpp` milik 4.8.

Sumber: [object.cpp @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/core/object/object.cpp),
[variant.cpp @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/core/variant/variant.cpp),
[Signal @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/doc/classes/Signal.xml),
[Using signals](https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html).
