---
name: godot-2d-movement
description: >
  Godot 4 CharacterBody2D movement in GDScript: platformer run and jump, top-down 8-direction
  motion, slopes and one-way platforms, with a headless landing test. Use when a 2D controller
  will not move, falls through the floor or is_on_floor() is always false. Not for coyote time and
  jump feel (`platformer`), RigidBody2D, raycasts or 3D (`godot-physics`) or tile levels
  (`godot-tilemap`).
---

# Godot 2D Movement (4.x)

Tulis controller `CharacterBody2D` yang mendarat, lari, lompat, dan meluncur sesuai yang diharapkan
engine, lalu buktikan dengan test headless. Targetnya **Godot 4.8**; cek `config/features` di
`project.godot` dan biarkan proyek lama tetap di versinya sendiri.

## Alur kerja

1. **Baca scene-nya dulu.** Buka `.tscn` player: root-nya harus `CharacterBody2D` dengan child
   `CollisionShape2D`/`CollisionPolygon2D`, dan nama action yang dipakai script harus ada di bawah
   `[input]` di `project.godot`.
2. **Pilih motion mode.** Platformer tetap pakai default `MOTION_MODE_GROUNDED`; game top-down set
   `MOTION_MODE_FLOATING`, yang nggak punya lantai atau plafon: tiap tabrakan dihitung sebagai
   dinding (`is_on_wall()`, `get_wall_normal()`), dan slide menjaga kecepatan konstan.
3. **Set `velocity`, lalu panggil `move_and_slide()` sekali per `_physics_process()`.** Dia nggak
   nerima argumen, menerapkan delta physics sendiri, dan menulis balik velocity setelah tabrakan.
4. **Baca hasilnya setelah pemanggilan:** `is_on_floor()`, `is_on_wall()`, `get_wall_normal()`,
   `get_slide_collision(i)`. Semuanya menggambarkan `move_and_slide()` terakhir, bukan frame saat
   ini.
5. **Oper urusan rasa.** Coyote time, jump buffering, tinggi lompat variabel, dan tuning puncak
   lompatan itu bagian `platformer`; skill ini nyediain hook Godot yang mereka baca
   (`is_on_floor()`, `velocity`).
6. **Verifikasi sebelum selesai** (path relatif terhadap folder skill ini):
   - Kalau `godot-nodes-scenes` terpasang, jalankan `python3 ../godot-nodes-scenes/scripts/check_godot_project.py <project>`
     setelah nambah atau mindahin scene dan script; benerin semua `ERROR`.
   - Copy `assets/test_character_controller.gd` ke `res://tests/`, set nama action di bagian atas
     sesuai proyek, lalu jalankan
     `godot --headless --path <project> --script res://tests/test_character_controller.gd -- res://player.tscn`.
     Exit 0 artinya body-nya mendarat, lompat, dan lari (atau, kalau floating, bergerak di dua sumbu
     tanpa drifting); tiap baris `FAIL` menyebut perilaku yang rusak. Di checkout baru jalankan
     `godot --headless --path <project> --import` dulu. Biar tetap jalan di CI, pakai
     `godot-gdscript-headless-testing`.
   - Kalau user mau rasa geraknya disetujui, minta mereka mainin dan laporin tinggi lompatan serta
     seberapa cepat karakternya berhenti; test-nya cuma membuktikan mekaniknya.

## Patterns

### 1. Platformer controller

```gdscript
extends CharacterBody2D

@export var speed := 200.0
@export var jump_velocity := -400.0

func _physics_process(delta: float) -> void:
    if not is_on_floor():
        velocity += get_gravity() * delta   # project gravity plus any Area2D override

    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = jump_velocity

    var dir := Input.get_axis("move_left", "move_right")
    if dir != 0.0:
        velocity.x = dir * speed
    else:
        velocity.x = move_toward(velocity.x, 0.0, speed)   # stops within one tick

    move_and_slide()
```

Buat kecepatan jatuh yang bisa di-tune dan mengabaikan setting proyek, ganti `get_gravity()` dengan
`Vector2(0, gravity)` yang di-export. Biar ada bobotnya, naikin bertahap dengan
`move_toward(velocity.x, dir * speed, accel * delta)`; versi lengkapnya ada di referensi.

### 2. Top-down 8-direction movement

```gdscript
extends CharacterBody2D

@export var speed := 220.0

func _ready() -> void:
    motion_mode = CharacterBody2D.MOTION_MODE_FLOATING

func _physics_process(_delta: float) -> void:
    # get_vector applies the action deadzones and caps the length at 1.
    velocity = Input.get_vector("move_left", "move_right", "move_up", "move_down") * speed
    move_and_slide()
```

### 3. Bereaksi ke apa yang disentuh body

```gdscript
func _physics_process(delta: float) -> void:
    # ... set velocity ...
    move_and_slide()
    for i in get_slide_collision_count():
        var other := get_slide_collision(i).get_collider()
        if other and other.is_in_group("enemies"):
            take_damage(1)
```

## Gotchas

- **Karakternya merayap** → `velocity` dikalikan `delta`. `move_and_slide()` udah menskalakan dengan
  physics step; cuma `move_and_collide()` yang nerima gerakan per frame.
- **`is_on_floor()` selalu false** → body-nya di `MOTION_MODE_FLOATING`, `up_direction` bukan
  `Vector2.UP`, nggak ada collision shape, layer lantai nggak ada di mask body ini, atau
  `move_and_slide()` belum jalan di tick ini (dia melaporkan pemanggilan terakhir).
- **Dia tembus lantai atau teleport** → kode menggerakkannya dengan `position +=` atau
  `global_position =`, yang melewati collision. Gerakin cuma lewat `velocity`; teleport cuma buat
  respawn.
- **Gerakan jitter atau tergantung frame rate** → movement jalan di `_process()`. Pakai
  `_physics_process()`; buat visual mulus di refresh rate tinggi, nyalakan
  `physics/common/physics_interpolation` ketimbang menggerakkan body di `_process()`.
- **Platform bergerak lolos dari bawah karakter** → itu `StaticBody2D`, yang nggak melaporkan
  velocity saat digerakkan. Jadikan `AnimatableBody2D`.
- **Merosot di tanjakan pas diam** → biarkan `floor_stop_on_slope` nyala (default) dan naikin
  `floor_snap_length` (default 1 px) biar body tetap nempel saat jalan turun. Lereng yang lebih
  curam dari `floor_max_angle` (default 45°) dihitung sebagai dinding.
- **Kode 3.x nggak bisa di-parse** → `move_and_slide(velocity, Vector2.UP)` udah nggak ada; set
  `velocity` dan `up_direction` sebagai properti dan panggil `move_and_slide()` tanpa argumen.
- **`The InputMap action "jump" doesn't exist` di log, dan karakternya nyuekin input** → action-nya
  nggak ada di `project.godot`. Test bawaan menambahkan action kosong yang nggak ketemu dan
  nge-print baris `note:`, jadi bisa lolos padahal game-nya gagal; baca note-nya dan benerin Input
  Map.

## References

- Baca `references/controller-recipes.md` buat platform satu arah (termasuk
  `one_way_collision_direction` di 4.7), platform bergerak, pantulan `move_and_collide()`, ramp
  akselerasi, dan properti utama `CharacterBody2D`.
- `assets/test_character_controller.gd` adalah test perilaku headless yang dipakai di langkah 6.

## Related skills

- `platformer`: coyote time, jump buffering, lompat variabel, dan rasa lompat di atas Pattern 1.
- `godot-physics`: collision layer dan mask, area, raycast, rigid body, karakter 3D.
- `physics-tuning`: diagnosis tunnelling dan jitter yang netral engine.
- `godot-animation`: menggerakkan sprite dan state machine dari `velocity` dan status lantai.
- `camera-systems`: kamera yang ngikutin karakter ini.
- `godot-gdscript-headless-testing`: menjalankan test controller di CI.

## Version notes

[Migrasi Godot 4.8](https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.8.html)

Proyek baru secara default mengabaikan input gamepad saat nggak fokus.
Cek `input_devices/joypads/ignore_joypad_on_unfocused_application` dan coba lagi dengan window game
dalam keadaan fokus sebelum ngubah kode controller.

Terakhir diverifikasi: 2026-12-16 di Godot 4.8-stable: pola controller dan
`assets/test_character_controller.gd` lolos test headless repo, snippet GDScript-nya sudah dicek
kompilasi di binary headless 4.8, dengan error cuma untuk nama yang disediakan proyek kamu, dan
catatan di bawah cocok dengan class reference 4.8.

- `CollisionShape2D`/`CollisionPolygon2D.one_way_collision_direction` baru di 4.7 (default
  `Vector2(0, 1)`); versi sebelumnya selalu memblokir dari sisi atas lokal shape.
- `get_gravity()` di physics body ada sejak 4.3.
- Sumber: [Godot releases](https://github.com/godotengine/godot/releases),
  [CharacterBody2D](https://docs.godotengine.org/en/stable/classes/class_characterbody2d.html),
  [Using CharacterBody2D](https://docs.godotengine.org/en/stable/tutorials/physics/using_character_body_2d.html).
