# Referensi physics body & space query (Godot 4.x)

Pendamping mendalam buat `godot-physics`. Pakai sufiks `2D`/`3D` sesuai world kamu.

## Cheat sheet tipe body

| Node | Gerak? | Disimulasikan? | Digerakkan lewat | Dipakai buat |
|------|--------|-----------|-----------|---------|
| `StaticBody2D/3D` | Nggak | Nggak | (jangan) | Geometri level, dinding, lantai |
| `AnimatableBody2D/3D` | Ya (script/anim) | Nggak | animasi / `position` | Platform bergerak, pintu |
| `RigidBody2D/3D` | Ya | Ya | gaya / impuls / `linear_velocity` | Properti, puing, bola |
| `CharacterBody2D/3D` | Ya (script) | Nggak | `velocity` + `move_and_slide()` | Player, musuh |
| `Area2D/3D` | Ya | Nggak (cuma deteksi) | `position` | Trigger, hurt/hitbox, air |

## Helper collision layer/mask

```gdscript
set_collision_layer_value(bit, enabled)   # 1-based bit (matches editor checkboxes)
set_collision_mask_value(bit, enabled)
get_collision_layer_value(bit) -> bool
collision_layer = 0b0101                   # raw bitmask (advanced)
```

Kasih nama layer di Project Settings > Layer Names > 2D/3D Physics biar checkbox di editor kebaca
seperti `Player`, `Walls`, `Enemies`.

## Kontrol RigidBody

```gdscript
apply_central_impulse(v)     # instant velocity change at center of mass
apply_impulse(v, pos)        # impulse at an offset -> adds spin
apply_central_force(v)       # continuous force (apply each _physics_process)
apply_torque_impulse(t)      # instant angular change
linear_velocity = v          # direct set (use sparingly)
freeze = true                # stop simulation; freeze_mode = FREEZE_MODE_KINEMATIC|STATIC
gravity_scale = 0.0          # disable gravity for this body
```

Kontrol penuh lewat `_integrate_forces`:

```gdscript
func _integrate_forces(state: PhysicsDirectBodyState3D) -> void:
    state.linear_velocity = state.linear_velocity.limit_length(max_speed)
    # To teleport safely: state.transform = new_transform; state.linear_velocity = Vector3.ZERO
```

Nyalakan `contact_monitor` dan set `max_contacts_reported > 0` buat nerima
`body_entered`/`body_exited` di RigidBody.

## Space-state query (lewat kode, tanpa node)

```gdscript
var space := get_world_3d().direct_space_state

# Ray
var rq := PhysicsRayQueryParameters3D.create(from, to)
rq.collision_mask = 0b0010
rq.exclude = [self.get_rid()]
var hit := space.intersect_ray(rq)   # {position, normal, collider, collider_id, rid, shape, face_index}

# Shape overlap (e.g. "what's inside this sphere?")
var shape := SphereShape3D.new(); shape.radius = 2.0
var sq := PhysicsShapeQueryParameters3D.new()
sq.shape = shape
sq.transform = Transform3D(Basis(), global_position)
var hits := space.intersect_shape(sq, 32)  # array of {collider, rid, shape}
```

`intersect_point` (pilih titik) dan `cast_motion`/`collide_shape` (test sweep dan kontak) ada di
space state 2D maupun 3D. Space-state query harus jalan saat physics (`_physics_process`) biar
datanya valid.

## Tips node RayCast

- Set `target_position` (relatif terhadap node) dan `enabled = true`.
- `is_colliding()`, `get_collider()`, `get_collision_point()`, `get_collision_normal()`.
- `collide_with_areas` / `collide_with_bodies` mengatur apa yang dideteksi.
- Setelah mindahin ray dalam satu frame, panggil `force_raycast_update()` sebelum baca.
- `add_exception(node)` / `add_exception_rid(rid)` buat ngelewatin collider tertentu.

## Joint

`PinJoint`, `HingeJoint`, `SliderJoint`, `Generic6DOFJoint` (3D) dan `PinJoint2D`,
`GrooveJoint2D`, `DampedSpringJoint2D` (2D) menghubungkan dua body. Assign `node_a`/`node_b` ke path
body-nya. Pakai buat ragdoll, rantai, kendaraan, platform berayun.

## One-way collision

Di `CollisionShape2D`/`CollisionPolygon2D`, nyalakan **one_way_collision** biar body cuma bisa lewat
dari satu sisi (platform). Shape memblokir gerakan sepanjang `one_way_collision_direction` (Godot
4.7+, default `Vector2(0, 1)`: benda mendarat di atas dan tembus dari bawah); sebelum 4.7 arah bawah
lokal itu tetap.

## Area yang memengaruhi physics

`Area` bisa meng-override gravity/damping di wilayahnya (`gravity_space_override` + `gravity`,
`linear_damp_space_override` + `linear_damp`; nilainya nggak ngefek selama override mode-nya
`SPACE_OVERRIDE_DISABLED`, yaitu default) — berguna buat air, angin, atau zona gravitasi rendah yang
memengaruhi RigidBody apa pun di dalamnya.
