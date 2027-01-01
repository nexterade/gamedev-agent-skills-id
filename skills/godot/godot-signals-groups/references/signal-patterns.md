# Referensi pola signal & group (Godot 4.x)

Pendamping mendalam buat `godot-signals-groups`.

Contents: flag koneksi · bind vs unbind · signal custom dengan argumen bertipe · await signal dengan
timeout · disconnect dengan aman · API group · signal vs direct call · event bus global (autoload)

## Flag koneksi

`Object.connect` / `Signal.connect` menerima bitmask flag:

- `CONNECT_ONE_SHOT` — otomatis disconnect setelah emission pertama.
- `CONNECT_DEFERRED` — panggil callback saat idle (akhir frame), bukan langsung. Berguna kalau
  handler ngubah tree saat physics.
- `CONNECT_PERSIST` — koneksinya disimpan bareng scene (koneksi buatan editor).
- `CONNECT_REFERENCE_COUNTED` — beberapa koneksi identik dihitung referensinya, jadi butuh disconnect
  sebanyak itu juga.
- `CONNECT_APPEND_SOURCE_OBJECT` (4.5+) — menambahkan objek yang emit sebagai argumen terakhir, jadi
  satu handler bisa ngebedain beberapa emitter:
  `button.pressed.connect(_on_any_pressed, CONNECT_APPEND_SOURCE_OBJECT)` dengan
  `func _on_any_pressed(source: Button) -> void`.

```gdscript
sig.connect(cb, CONNECT_ONE_SHOT | CONNECT_DEFERRED)
```

## bind vs unbind

- `cb.bind(a, b)` — menambahkan `a, b` di akhir daftar argumen saat dipanggil.
- `cb.unbind(n)` — membuang `n` argumen signal terakhir. Praktis kalau handler nggak peduli sama
  payload signal: `sig.connect(_refresh.unbind(sig_arg_count))`.

## Signal custom dengan argumen bertipe

```gdscript
signal stat_changed(stat_name: String, old_value: int, new_value: int)

var stats: Dictionary[String, int] = {}

func set_stat(stat: String, value: int) -> void:
    var old: int = stats.get(stat, 0)   # get() returns Variant, so type the variable
    stats[stat] = value
    stat_changed.emit(stat, old, value)
```

Parameter bertipe berfungsi sebagai dokumentasi dan bikin dialog koneksi di editor nampilin nama
argumen. `emit()` nggak mengeceknya terhadap deklarasi; ketidakcocokan muncul sebagai error saat
handler yang terhubung dipanggil dengan jumlah argumen yang salah.

## Await signal dengan timeout

`await` nggak punya timeout bawaan. Adu signal-nya dengan timer: dua-duanya menyelesaikan satu
signal pembantu, lalu await signal itu:

```gdscript
signal _race_finished(signal_won: bool)

## Returns true if `sig` fired within `seconds`, false on timeout.
func await_signal_or_timeout(sig: Signal, seconds: float) -> bool:
    var on_signal := func(..._args: Array) -> void: _race_finished.emit(true)
    var on_timeout := func() -> void: _race_finished.emit(false)
    var timer := get_tree().create_timer(seconds)
    sig.connect(on_signal, CONNECT_ONE_SHOT)
    timer.timeout.connect(on_timeout, CONNECT_ONE_SHOT)
    var won: bool = await _race_finished
    if sig.is_connected(on_signal):          # the loser is still connected
        sig.disconnect(on_signal)
    if timer.timeout.is_connected(on_timeout):
        timer.timeout.disconnect(on_timeout)
    return won

# Usage: if not await await_signal_or_timeout($Door.opened, 2.0): print("door stuck")
```

Rest parameter `..._args` (Godot 4.5+) bikin satu helper bisa nerima signal dengan jumlah argumen
berapa pun. Jalankan satu adu per node dalam satu waktu; dua pemanggilan yang tumpang tindih berbagi
`_race_finished`.

Buat kebanyakan gameplay, await `animation_finished`, `timeout`, atau `tween_finished` langsung itu
lebih bersih.

## Disconnect dengan aman

```gdscript
if sig.is_connected(cb):
    sig.disconnect(cb)
```

Koneksi otomatis dihapus saat emitter atau objek pemilik Callable di-free. **Lambda** dimiliki oleh
objek yang script-nya bikin dia, bukan oleh node yang di-capture: kalau node yang di-capture di-free,
lambda-nya tetap terhubung dan error ("Lambda capture at index 0 was freed") saat signal berikutnya
ditembak. Tiap ekspresi `func():` juga Callable baru, jadi `is_connected()` nggak bisa ngenalin
pengulangan dan tiap re-connect numpuk satu pemanggilan lagi. Simpan lambda di variabel biar bisa
di-disconnect, atau connect method di listener aja.

## Group: API lengkap

```gdscript
add_to_group("saveable")                       # optional 2nd arg: persistent
remove_from_group("saveable")
is_in_group("saveable")
get_tree().get_nodes_in_group("saveable")      # Array[Node]
get_tree().get_first_node_in_group("player")   # first match or null
get_tree().call_group("enemies", "method", arg)
get_tree().set_group("enemies", "modulate", Color.RED)  # set a property on all
```

`call_group` punya varian berflag (`call_group_flags`) buat pemanggilan deferred/unique-only.

## Signal vs direct call — kapan pakai yang mana

- **Signal** kalau emitter nggak perlu tahu atau peduli siapa yang dengar (scene reusable,
  satu-ke-banyak, memisahkan UI dari logic).
- **Direct call** kalau ada hubungan owner→owned yang jelas dan coupling-nya nggak masalah
  (controller manggil method di komponen yang dia bikin). Kebanyakan signal di kode yang emang
  nempel erat cuma nambah lapisan tanpa manfaat.

## Event bus global (autoload)

Buat event yang nyebrang scene, deklarasikan signal di autoload dan biarkan scene mana pun emit atau
connect:

```gdscript
# Events.gd (autoload). Emit: Events.player_died.emit(). Listen: Events.player_died.connect(...)
extends Node
signal player_died
signal level_completed(level_id: int)
```
