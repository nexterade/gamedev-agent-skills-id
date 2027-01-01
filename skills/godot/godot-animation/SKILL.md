---
name: godot-animation
description: >
  Godot 4 animation APIs: AnimationPlayer, AnimationTree state machines, AnimatedSprite2D and
  create_tween() Tweens, with a headless state test. Use when travel() does nothing, an animation
  will not play, a tween snaps back or the log says "Animation not found". Not for easing choices
  (`game-feel`), sprite art (`create-game-assets`) or Unity (`unity-animation`).
---

# Godot Animation (4.x)

Jalankan clip, blend, dan tween sesuai yang diharapkan Godot, lalu buktikan nama dan state-nya
dengan test headless. Targetnya **Godot 4.8**; cek `config/features` di `project.godot` dulu.

## Alur kerja

1. **Pilih satu pemilik per properti.** `AnimationPlayer` menyimpan clip ber-keyframe.
   `AnimationTree` yang aktif memainkan clip itu dan memegang track-nya, jadi kode ngomong ke tree.
   `Tween` buat gerakan pendek yang digerakkan kode (pop UI, fade, gerakan sekali jalan).
2. **Karakter:** clip di `AnimationPlayer`, lalu `AnimationTree` dengan `anim_player` mengarah ke
   situ, `active = true`, dan `AnimationNodeStateMachine` atau blend space sebagai `tree_root`.
   Sprite sheet: `AnimatedSprite2D` + `SpriteFrames`, atau key `frame` di sebuah clip.
3. **Gerakkan dari state gameplay**, bukan input: pilih state dari velocity dan cek lantai tiap
   physics tick lalu panggil `travel()`; set posisi blend lewat path `parameters/`.
4. **Event:** `animation_finished` buat clip yang nggak loop, track Call Method buat hit dan
   langkah kaki yang pas di frame.
5. **Verifikasi sebelum selesai** (path relatif terhadap folder skill ini):
   - Kalau `godot-nodes-scenes` terpasang, jalankan `python3 ../godot-nodes-scenes/scripts/check_godot_project.py <project>`
     setelah ngedit file `.tscn`; dia nangkep path resource dan path node `parent=` yang rusak. Test
     headless di bawah mencakup `anim_player`.
   - Jalankan scene headless dan baca log-nya, karena Godot keluar dengan 0 setelah error-error ini:
     `godot --headless --path <project> --quit-after 300 res://player.tscn > run.log 2>&1`, lalu
     `grep -nE "SCRIPT ERROR|^ERROR:" run.log`. "Animation not found", "No such node" (target
     `travel()` salah), dan "started with no Tweeners" semuanya muncul di situ.
   - Copy `assets/test_animation_states.gd` ke `res://tests/`, daftarkan nama clip dan state yang
     dipakai kode, lalu jalankan dengan `godot --headless --path <project> --script res://tests/test_animation_states.gd`.
     Set `STATES` jadi rute berurutan di root machine yang flat. Cek-nya mulai di state pertama,
     nyari path yang aktif, dan maju setengah detik per state. Sesuaikan dengan timing kamu. Cek
     tree dilewati kalau node-nya nggak ada. Tes kondisi otomatis secara terpisah pakai input asli.
     Lihat `godot-gdscript-headless-testing` buat CI.
   - Periksa gerakan saat dimainkan atau di rekaman buat nyari pop, sliding, dan transisi yang
     timing-nya meleset. Cek state headless doang nggak bisa memverifikasi tampilannya.

## Patterns

### 1. Mainkan clip dan lanjut setelah selesai

```gdscript
@onready var anim: AnimationPlayer = $AnimationPlayer

func attack() -> void:
    anim.play("attack")                 # must not loop, or the signal never comes
    await anim.animation_finished
    anim.play("idle")
```

### 2. State machine: travel antar state

```gdscript
@onready var tree: AnimationTree = $AnimationTree
@onready var playback: AnimationNodeStateMachinePlayback = tree.get("parameters/playback")

func _physics_process(_delta: float) -> void:
    var moving := velocity.length() > 5.0
    playback.travel(&"run" if moving else &"idle")   # follows the graph's transitions
```

`travel()` mengikuti transisi yang aktif, tapi teleport kalau nggak ada rute. Sampai di target saja
bisa nyembunyiin graph yang terputus. `start(&"state")` lompat langsung ke sana. Manggil `travel()`
tiap tick dengan state yang sedang aktif nggak me-restart-nya.

### 3. Blend space: blend arah lari dengan parameter 2D

```gdscript
# tree.tree_root is an AnimationNodeBlendSpace2D with idle/run points placed in it.
func update_locomotion(input_dir: Vector2) -> void:
    tree.set("parameters/blend_position", input_dir)
# If the blend space is instead a child named "Move" in a blend tree/state machine,
# its parameter is "parameters/Move/blend_position".
```

### 4. Tween: munculin elemen UI dengan efek pop

```gdscript
func pop_in(node: Control) -> void:
    node.pivot_offset_ratio = Vector2(0.5, 0.5)       # scale from the centre, even after resizes
    node.scale = Vector2.ZERO
    node.modulate.a = 0.0
    var tw := create_tween().set_parallel(true)
    tw.tween_property(node, "scale", Vector2.ONE, 0.2) \
        .set_trans(Tween.TRANS_BACK).set_ease(Tween.EASE_OUT)
    tw.tween_property(node, "modulate:a", 1.0, 0.2)   # sub-property via ":"
```

## Gotchas

- **Nggak ada yang bergerak dan `travel()` nggak ngapa-ngapain** → `AnimationTree.active` false atau
  `anim_player` kosong atau mengarah ke node yang salah.
- **`await anim.animation_finished` nggak pernah balik** → clip-nya loop; clip yang loop nggak emit
  signal itu. Await clip yang nggak loop, atau pakai key Call Method di akhir loop.
- **`Animation not found` buat clip yang dipunyai model** → importer 3D memotong akhiran `_loop`,
  `-loop`, `_cycle`, atau `-cycle` (huruf apa pun) dan bikin clip-nya loop: `Idle_Loop` jadi `Idle`.
- **`play("run")` nggak me-restart clip** → memainkan clip yang sedang main lanjut dari posisi
  sekarang. Panggil `stop()` dulu atau `seek(0.0, true)` buat restart.
- **Tree dan kode berantem** → selama `AnimationTree` aktif, `AnimationPlayer.play()` pada clip yang
  sama ditimpa. Ganti state lewat tree.
- **Path parameter salah** → parameter root diawali `parameters/` (`parameters/playback`,
  `parameters/blend_position`); child bernama menambahkan namanya (`parameters/Move/blend_position`).
  Inspector tree menampilkannya di bawah Parameters.
- **`Tween (bound to ...): started with no Tweeners`** → `create_tween()` dipanggil dan nggak ada
  yang ditambahkan di frame itu, sering di cabang yang return lebih awal. Bikin tween tepat sebelum
  nambah step.
- **`Infinite loop detected` dan tween-nya mati** → `set_loops()` (0 = selamanya) di tween yang
  step-nya nggak makan waktu, misalnya cuma `tween_callback()`. Tambahkan `tween_interval()`.
- **Tween macet** → `node.create_tween()` pause selama node itu di luar tree dan mati saat node
  di-free; `get_tree().create_tween()` nggak terikat. Tween itu sekali pakai: bikin baru buat tiap
  animasi dan `kill()` yang lama biar dua tween nggak berantem.
- **Tween scale atau rotasi di child `Container` balik lagi** → container me-reset transform child.
  Di 4.7+ set `offset_transform_enabled = true` dan tween
  `offset_transform_scale`/`_rotation`/`_position`, yang cuma berpengaruh visual.
- **Tween `modulate` menimpa channel lain** → tween `"modulate:a"` aja.
- **Kode 3.x** → nggak ada node `Tween` dan nggak ada `yield`; pakai `create_tween()` dan
  `await anim.animation_finished`.

## References

- Baca `references/animation-tree-and-tween.md` buat transisi dan advance condition, root motion,
  node one-shot dan blend-tree, track Call Method, `SpriteFrames`, dan API Tween lengkap termasuk
  `tween_await()` di 4.7.
- `assets/test_animation_states.gd` adalah test headless yang dipakai di langkah 5.

## Related skills

- `godot-2d-movement`: velocity dan status lantai yang menentukan animasi.
- `game-feel`: easing, squash, dan timing mana yang dipakai.
- `godot-ui-control`: UI yang dianimasikan tween.
- `godot-3d-essentials`: scene karakter 3D yang digerakkan AnimationTree.
- `godot-gdscript-headless-testing`: menjalankan test animasi di CI.

## Version notes

[Migrasi Godot 4.8](https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.8.html)

`AnimationNodeBlendSpace2D.triangles` sudah dihapus. Cek akses triangle lewat method di
`AnimationNodeBlendSpace2D` saat upgrade editor custom.

Terakhir diverifikasi: 2026-12-16 di Godot 4.8-stable: pola blend-space dan
`assets/test_animation_states.gd` lolos test headless repo, snippet GDScript-nya sudah dicek
kompilasi di binary headless 4.8, dengan error cuma untuk nama yang disediakan proyek kamu (cheat
sheet API dicek nama per nama terhadap class reference 4.8), dan catatan di bawah cocok dengan class
reference 4.8.

- Baru di 4.7: `Tween.tween_await()` dengan `AwaitTweener.set_timeout()`, dan properti Control
  `offset_transform_*`.
- `Control.pivot_offset_ratio` (Pattern 4) ada sejak 4.6; sebelum itu, set
  `pivot_offset = size / 2` setelah layout.
- Sumber: [Godot releases](https://github.com/godotengine/godot/releases),
  [Godot 4.7 release page](https://godotengine.org/releases/4.7),
  [AnimationTree](https://docs.godotengine.org/en/stable/classes/class_animationtree.html),
  [Tween](https://docs.godotengine.org/en/stable/classes/class_tween.html).
