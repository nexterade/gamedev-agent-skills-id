# Resep controller 2D (Godot 4.x)

Pendamping mendalam buat `godot-2d-movement`. Coyote time, jump buffering, dan tinggi lompat
variabel ada di skill `platformer`.

## Platform satu arah

Centang **One Way Collision** di `CollisionShape2D` / `CollisionPolygon2D` milik platform (atau set
`one_way_collision = true`). Dengan `one_way_collision_direction` default `Vector2(0, 1)`, body
mendarat di atas dan tembus dari bawah. Properti arah ini baru di 4.7; versi sebelumnya selalu pakai
arah bawah lokal shape, jadi kamu harus memutar node-nya buat dapet dinding satu arah. Naikin
`one_way_collision_margin` (default 1) kalau body yang cepat jebol ke bawah.

Buat turun tembus dengan sengaja, hapus layer platform dari mask body selama beberapa physics frame
dengan `set_collision_mask_value(layer, false)`, lalu kembalikan.

## Platform bergerak

Jadikan platform `AnimatableBody2D` dan gerakkan dengan `AnimationPlayer`, `Tween`, atau kode.
Biarkan `sync_to_physics` nyala (default) biar geraknya seirama dengan physics. `CharacterBody2D`
yang berdiri di atasnya ikut terbawa oleh `move_and_slide()`:

- `platform_floor_layers` (default: semua layer) menentukan lantai mana yang bisa membawa body.
- `platform_on_leave` menentukan nasib velocity platform saat body pergi:
  `PLATFORM_ON_LEAVE_ADD_VELOCITY` (default, body mempertahankan momentumnya),
  `ADD_UPWARD_VELOCITY` atau `DO_NOTHING`.

## move_and_collide(): respons tabrakan manual

Pakai ini kalau kamu mau respons sendiri, misalnya pantulan, ketimbang slide:

```gdscript
func _physics_process(delta: float) -> void:
    var collision := move_and_collide(velocity * delta)   # this one takes per-frame motion
    if collision:
        velocity = velocity.bounce(collision.get_normal())
```

`KinematicCollision2D` menyediakan `get_normal()`, `get_collider()`, `get_position()`,
`get_remainder()`, dan `get_travel()`. `move_and_collide(motion, true)` cuma ngetes gerakannya.

## Akselerasi dan friksi

```gdscript
@export var accel := 1500.0
@export var friction := 1800.0

func _physics_process(delta: float) -> void:
    var dir := Input.get_axis("move_left", "move_right")
    var target := dir * speed
    var rate := accel if dir != 0.0 else friction
    velocity.x = move_toward(velocity.x, target, rate * delta)
    move_and_slide()
```

Dengan friksi rendah, cek "stops within 1 s" di test bawaan bisa sengaja gagal; naikin jumlah
frame-nya, bukan friksinya, kalau luncuran itu memang disengaja.

## Properti CharacterBody2D yang perlu diketahui (default 4.7)

| Properti | Default | Kenapa penting |
|---|---|---|
| `up_direction` | `Vector2.UP` | Menentukan lantai, dinding, dan plafon. |
| `floor_max_angle` | 45° (0.785 rad) | Lereng lebih curam dihitung dinding. |
| `floor_snap_length` | 1 px | Naikin biar tetap nempel saat jalan turun. |
| `floor_stop_on_slope` | true | Mencegah merosot diam di lereng. |
| `floor_constant_speed` | false | True bikin kecepatan naik dan turun sama. |
| `max_slides` | 4 | Iterasi collision per `move_and_slide()`. |
| `safe_margin` | 0.08 | Makin tinggi, deteksi lantai dan dinding makin andal, presisi berkurang. |
| `slide_on_ceiling` | true | False menghentikan gerak ke atas saat kena plafon. |
