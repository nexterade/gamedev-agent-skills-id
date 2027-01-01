---
name: godot-physics
description: >
  Godot 4 physics API in 2D and 3D: body and Area types, collision_layer and mask bits, Area
  signals for hurtboxes, RayCast and space queries, and Jolt (3D default since 4.6). Use when
  objects pass through each other, body_entered never fires or a raycast hits itself. Not for
  engine-neutral jitter and tunnelling (`physics-tuning`) or CharacterBody movement
  (`godot-2d-movement`).
---

# Godot Physics (4.x, 2D + 3D)

Pilih tipe body, sambungkan collision layer dan mask, deteksi overlap, tembak ray, dan tahu di mana
Jolt berbeda. Tukar sufiks `2D`/`3D` sesuai kebutuhan. Targetnya **Godot 4.8** (lihat Version
notes). 2D selalu pakai engine 2D milik Godot sendiri.

## Kapan dipakai

- Memilih tipe body, mengatur layer/mask biar benda yang tepat saling tabrak, deteksi overlap
  (trigger, hurtbox) dengan `Area`, gaya/impuls di `RigidBody`, atau ray buat line-of-sight dan cek
  tanah.

**Kapan *nggak* dipakai:** controller `move_and_slide` → `godot-2d-movement`; setup collision tile →
`godot-tilemap`; rasa yang netral engine (timestep, massa, jitter, strategi CCD) →
`physics-tuning`.

## Alur kerja

1. **Buat 3D, cek engine mana yang jalan** sebelum debugging perilaku. Di `project.godot`,
   `[physics]` `3d/physics_engine="Jolt Physics"` artinya Jolt; nggak ada baris itu (`DEFAULT`)
   artinya GodotPhysics3D. Proyek baru 4.6+ menulis baris Jolt. API-nya sama, tapi joint, face index
   ray, kontak kinematic, dan margin beda (lihat Gotchas).
2. **Pilih tipe body:** `StaticBody` nggak pernah gerak; `AnimatableBody` digerakkan kode atau
   animasi dan mendorong yang lain (platform, pintu); `RigidBody` disimulasikan (gerakkan dengan
   gaya, impuls, atau `linear_velocity`, jangan pernah `position`); `CharacterBody` dikendalikan
   script; `Area` cuma mendeteksi dan bisa meng-override gravity/damping. Tiap body butuh child
   `CollisionShape`/`CollisionPolygon` yang nggak kosong.
3. **Atur layer dan mask.** Layer itu body-nya *apa*; mask itu apa yang dia *pindai*. A mendeteksi B
   cuma kalau bit layer B ada di mask A. Kasih nama bit-nya di `project.godot` biar nilai `.tscn`
   bisa dibaca:

   ```ini
   [layer_names]
   2d_physics/layer_1="player"
   2d_physics/layer_2="walls"
   2d_physics/layer_3="enemies"
   ```

   Di `.tscn`, `collision_layer = 1` dan `collision_mask = 6` (bit 2 dan 3) itu integer biasa; bit
   *n* adalah `1 << (n - 1)`. Di kode, `set_collision_mask_value(3, true)` pakai nomor berbasis 1
   yang sama dengan checkbox di editor.
4. **Deteksi overlap** dengan signal `Area` (`body_entered`, `area_entered`); `monitoring` di Area
   yang mendeteksi, `monitorable` di yang dideteksi.
5. **Tembak ray** dengan node `RayCast2D/3D` (di-poll tiap physics frame) atau query sekali jalan
   `direct_space_state` (Pattern 2).
6. **Cek sebelum selesai.** Physics jalan normal di bawah `--headless`, jadi buktikan perilakunya
   dengan test runner ketimbang mendeskripsikannya (Pattern 3). Jalankan
   `godot --headless --path . --script res://tests/test_physics.gd` dan baca exit code serta baris
   `SCRIPT ERROR`/`ERROR:` apa pun. Bandingkan jumlah kontak, normal, dan posisi di tick yang gagal
   dan setelah diperbaiki. Kalau ada display, `godot --path . --debug-collisions` menampilkan
   geometrinya. Sebutkan cek yang nggak bisa kamu jalankan. Kalau kamu ngedit file `.tscn` manual,
   jalankan juga `scripts/check_godot_project.py <project-dir>` dari skill `godot-nodes-scenes`.

## Patterns

### 1. RigidBody: impuls, gaya, dan teleport yang aman

```gdscript
extends RigidBody3D

var _teleport_to: Variant = null

func push(direction: Vector3) -> void:
    apply_central_impulse(direction * 8.0)      # one-off velocity change

func teleport(to: Transform3D) -> void:
    _teleport_to = to                           # applied inside the solver step

func _integrate_forces(state: PhysicsDirectBodyState3D) -> void:
    if _teleport_to != null:
        state.transform = _teleport_to
        state.linear_velocity = Vector3.ZERO
        state.angular_velocity = Vector3.ZERO
        _teleport_to = null
```

### 2. Ray sekali jalan yang ngelewatin penembaknya

```gdscript
func ground_under(from: Vector2) -> Dictionary:
    var space := get_world_2d().direct_space_state
    var query := PhysicsRayQueryParameters2D.create(from, from + Vector2(0, 64))
    query.collision_mask = 0b10                  # layer 2 only ("walls")
    query.exclude = [get_rid()]                  # Array[RID], not nodes
    return space.intersect_ray(query)            # {} on miss, else collider/position/normal
```

Panggil dari `_physics_process`; data space-state cuma valid selama physics step.

### 3. Test headless: Area melihat sebuah body

```gdscript
# res://tests/test_physics.gd
extends SceneTree

func _initialize() -> void:
    var level: Node = load("res://levels/test_arena.tscn").instantiate()
    root.add_child(level)
    for _i in 3:
        await physics_frame                      # overlap lists update once per step
    var hurtbox: Area2D = level.get_node("Hurtbox")
    var player: Node2D = level.get_node("Player")
    var ok := hurtbox.overlaps_body(player)
    print("hurtbox sees player: ", ok)
    quit(0 if ok else 1)
```

Taruh kedua node biar overlap di scene test. Bentuk yang sama berlaku buat "peti mendarat di lantai"
(bandingkan `global_position.y` setelah N frame) atau "ray kena dinding". Tambahkan counter seperti
di `godot-gdscript-headless-testing` begitu assertion-nya lebih dari satu.

## Gotchas

- **Ketuker layer vs mask** itu bug paling umum. Deteksi bisa satu arah: A melihat B kalau layer B
  ada di mask A, apa pun isi mask B.
- **Menggerakkan RigidBody lewat `position`** berantem sama solver dan bikin tunnelling atau jitter.
  Pakai impuls, gaya, `linear_velocity`, `freeze`, atau set `state.transform` di
  `_integrate_forces` (Pattern 1).
- **Body yang digendong mental saat di-unfreeze** → dengan `FREEZE_MODE_KINEMATIC`, menggerakkannya
  lewat kode mengeset velocity-nya, dan teleport mengeset velocity yang sangat besar. Nolkan
  `linear_velocity` dan `angular_velocity` tepat setelah `freeze = false`, kecuali kamu memang mau
  efek lemparannya.
- **`body_entered` milik RigidBody sendiri nggak pernah nyala** kecuali `contact_monitor = true` dan
  `max_contacts_reported > 0`.
- **`Area` nggak nyala** kalau `monitoring`-nya mati, `monitorable` di Area lain mati, atau bit-nya
  nggak overlap. Toggle `monitoring` dari dalam handler signal enter/exit itu diblokir ("Function
  blocked during in/out signal"); pakai `set_deferred("monitoring", false)`.
- **`get_overlapping_bodies()` kosong tepat setelah spawn** → daftarnya di-update sekali per physics
  step. Await `physics_frame` atau pakai signal.
- **RayCast2D/3D baca data basi atau kosong** kalau `enabled` false atau kamu baca sebelum physics
  jalan. Baca di `_physics_process`; panggil `force_raycast_update()` setelah mindahin dia di tick
  yang sama.
- **Objek cepat tembus** dinding tipis → nyalakan `continuous_cd` di RigidBody (`true` di 3D; di 2D
  dia enum: `CCD_MODE_CAST_RAY`, atau `CCD_MODE_CAST_SHAPE` yang lebih presisi) atau sweep dengan
  ray/shape cast. Strategi tuning itu bagian `physics-tuning`.
- **"Can't change this state while flushing queries"** → kamu nambah/buang body atau shape di dalam
  callback physics. Pakai `call_deferred` / `set_deferred`.

### Bedanya di Jolt Physics (3D)

- **`face_index` selalu `-1`** di hasil `intersect_ray()` / `RayCast3D`. Set
  `physics/jolt_physics_3d/queries/enable_ray_cast_face_index=true` di `project.godot` kalau butuh
  (memori `ConcavePolygonShape3D` nambah kira-kira 25%).
- **Joint dengan satu body limitnya kebalik setelah ganti engine.** Jolt memperlakukan body tunggal
  itu sebagai `node_b` dengan `node_a` sebagai world; GodotPhysics3D memperlakukannya sebagai
  `node_a`. Pindahin body ke slot yang diharapkan Jolt, atau set
  `physics/jolt_physics_3d/joints/world_node` buat kompatibilitas dengan proyek lama.
- **Properti soft-limit joint nggak ngefek** di Jolt: `bias`/`damping`/`impulse_clamp` di
  `PinJoint3D`; `bias`/`softness`/`relaxation` di `HingeJoint3D` dan `ConeTwistJoint3D`;
  `angular_*` serta limit softness/restitution/damping di `SliderJoint3D`; limit
  softness/restitution/damping/erp di `Generic6DOFJoint3D`. Godot kasih warning kalau diset ke nilai
  non-default.
- **`RigidBody3D` kinematic yang di-freeze nggak melaporkan kontak** dengan body static atau
  kinematic, walaupun `max_contacts_reported > 0`. Nyalakan
  `physics/jolt_physics_3d/simulation/generate_all_kinematic_contacts` kalau gameplay butuh.
- **`margin` shape mengecilkan shape, bukan nambah padding**, jadi ukurannya tetap akurat tapi shape
  query bisa mengembalikan normal aneh di shape kecil; margin efektifnya berasal dari
  `physics/jolt_physics_3d/collisions/collision_margin_fraction`.
- **`Area3D` menembak `body_entered` buat `SoftBody3D`** di Jolt. Saring soft body dengan layer/mask
  kalau perilaku lama yang diharapkan.
- **Lantai `WorldBoundaryShape3D` ada di ketinggian yang salah setelah upgrade ke 4.7** → di Jolt,
  4.7 membaca `plane.d` dengan konvensi tanda Godot, kebalikan dari 4.6; balik tanda `d` di proyek
  yang di-tune di 4.6. Jolt juga membatasi ukuran efektif plane
  (`physics/jolt_physics_3d/limits/world_boundary_shape_size`), jadi body yang jauh dari origin bisa
  jatuh dari lantai "tak terbatas".

## References

- Baca `references/bodies-and-queries.md` kalau butuh tabel tipe body, API kontrol RigidBody
  lengkap, shape query (`intersect_shape`, `cast_motion`), opsi node RayCast, joint, one-way
  collision, atau override gravity/damping lewat Area.
- Baca halaman docs Godot [Using Jolt Physics](https://docs.godotengine.org/en/stable/tutorials/physics/using_jolt_physics.html)
  kalau ada perbedaan Jolt yang nggak ada di daftar di atas.

## Related skills

- `godot-2d-movement` buat controller `CharacterBody2D`.
- `godot-tilemap` buat collision shape tile dan layer-nya.
- `physics-tuning` buat rasa yang netral engine: timestep, massa, drag, CCD, jitter.
- `godot-3d-essentials` buat scene 3D tempat body-body ini tinggal.
- `godot-gdscript-headless-testing` biar test Pattern 3 tetap jalan di CI.

## Version notes

Terakhir diverifikasi: 2026-12-16 terhadap Godot 4.8-stable: setting dan catatan di bawah cocok
dengan class reference 4.8, dan snippet GDScript-nya sudah dicek kompilasi di binary headless 4.8,
dengan error cuma untuk nama yang disediakan proyek kamu (cheat sheet API dicek nama per nama
terhadap class reference 4.8).

- Jolt Physics itu engine 3D default buat proyek yang dibuat di 4.6 atau setelahnya; proyek lama
  tetap GodotPhysics3D sampai ada yang ganti.
- 4.7 membalik cara Jolt membaca `plane.d` milik `WorldBoundaryShape3D` dan menambahkan
  `one_way_collision_direction` di collision shape 2D.
- Setting `physics/jolt_physics_3d/*` yang disebut di atas ada di 4.8.

Sumber: [Godot 4.6 release](https://godotengine.org/releases/4.6),
[Upgrading from 4.6 to 4.7](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.7.html),
[ProjectSettings @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/doc/classes/ProjectSettings.xml),
[Area2D @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/doc/classes/Area2D.xml).
