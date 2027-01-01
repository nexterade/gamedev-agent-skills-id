# Referensi AnimationTree & Tween (Godot 4.x)

Pendamping mendalam buat `godot-animation`.

Contents: dasar AnimationPlayer; node AnimationTree; Root motion; AnimatedSprite2D (sprite sheet);
detail Tween (create_tween).

## Dasar AnimationPlayer

- Bikin clip di panel Animation editor; tiap clip nge-key properti node sepanjang waktu.
- Tipe track: **Property** (paling umum), **3D Position/Rotation/Scale**, **Blend Shape**,
  **Call Method** (panggil fungsi di sebuah keyframe), **Bezier Curve** (nilai melengkung),
  **Audio Playback**, **Animation Playback** (mainkan clip AnimationPlayer lain).
- Playback: `play("name")`, `play_backwards("name")`, `stop()`, `pause()`,
  `seek(time, true)`, `speed_scale`, `queue("next")`.
- Signal: `animation_finished(name)`, `animation_started(name)`,
  `current_animation_changed(name)`.
- Set loop mode clip di panel (None / Linear / Ping-Pong).

**Track Call Method** memanggil fungsi di node yang di-key — mantap buat spawn hitbox tepat di frame
serangan. Nggak ada track signal: buat emit signal di sebuah frame, key method yang meng-emit-nya.
Method key nggak jalan saat kamu preview animasi di editor (aturan keamanan), jadi tes di game yang
berjalan.

## Node AnimationTree

Set `AnimationTree.tree_root` ke salah satu:

- `AnimationNodeStateMachine` — state bernama dengan transisi, dikendalikan lewat objek playback
  (contoh pertama di bawah). Transisi bisa diset **Immediate**, **Sync**, atau **At End**, dan
  digerbang dengan **advance condition** (boolean yang kamu set) atau advance expression.
- `AnimationNodeBlendSpace1D` / `BlendSpace2D` — taruh clip di titik-titik; set
  `"parameters/blend_position"` kalau blend space-nya root, atau
  `"parameters/<name>/blend_position"` buat child bernama (mis. locomotion berarah).
- `AnimationNodeBlendTree` — graph berisi node blend/add/one-shot dengan output bernama.
- `AnimationNodeOneShot` — tembak animasi sekali (mis. reaksi kena pukul) di atas animasi dasar.

```gdscript
func drive_tree(tree: AnimationTree) -> void:
    var sm: AnimationNodeStateMachinePlayback = tree.get("parameters/playback")
    sm.travel("attack")          # finds a path through transitions to "attack"
    sm.start("idle")             # jump immediately, ignoring transitions
    print(sm.get_current_node()) # current state name
    tree.set("parameters/conditions/is_dead", true)   # an advance condition
    # A OneShot node named "Shot" inside a blend tree:
    tree.set("parameters/Shot/request", AnimationNodeOneShot.ONE_SHOT_REQUEST_FIRE)
```

Path parameter diawali `"parameters/"`, lalu tambahkan tiap child bernama sepanjang path dan
propertinya. Root sendiri nggak nambah nama: posisi blend root itu `"parameters/blend_position"`;
playback state machine root itu `"parameters/playback"`.

## Root motion

Buat animasi yang menggerakkan karakter lewat skeleton: set `AnimationTree.root_motion_track` ke
track gerakan, lalu tiap physics frame terapkan `tree.get_root_motion_position()` (dan rotasi) ke
body. Berguna buat locomotion sinematik yang digerakkan animasi.

## AnimatedSprite2D (sprite sheet)

```gdscript
@onready var spr: AnimatedSprite2D = $AnimatedSprite2D   # uses a SpriteFrames resource

func face(dir: float) -> void:
    spr.flip_h = dir < 0.0
    spr.play("walk")          # animation names defined in the SpriteFrames editor
    # spr.frame, spr.speed_scale, signal animation_finished, frame_changed
```

`SpriteFrames` menyimpan animasi bernama, masing-masing berupa daftar frame texture dengan FPS dan
flag loop. Alternatifnya, keyframe `frame` / `region_rect` di `AnimationPlayer`.

## Detail Tween (create_tween)

```gdscript
var tw := create_tween()
tw.tween_property(obj, "position", target, 0.5)        # interpolate a property
tw.tween_property(obj, "modulate:a", 0.0, 0.3)         # sub-property
tw.tween_interval(0.2)                                 # wait
tw.tween_callback(func(): print("done"))               # call a function
tw.tween_method(_set_progress, 0.0, 1.0, 1.0)          # call setter over time
tw.tween_await(dialog.closed).set_timeout(5.0)         # 4.7+: pause until a signal fires

tw.set_parallel(true)        # subsequent tweens run together (default is sequential)
tw.set_loops(3)              # repeat (0 = infinite)
tw.set_trans(Tween.TRANS_SINE)
tw.set_ease(Tween.EASE_IN_OUT)
await tw.finished            # signal when complete
tw.kill()                    # cancel early
```

Transisi: `TRANS_LINEAR/SINE/QUINT/QUART/QUAD/EXPO/ELASTIC/CUBIC/CIRC/BOUNCE/BACK/SPRING`.
Ease: `EASE_IN/OUT/IN_OUT/OUT_IN`. Rangkai method di `PropertyTweener` yang dikembalikan:
`.set_delay(0.1)`, `.from(start)`, `.from_current()`, `.as_relative()`.

`Node.create_tween()` mengikat tween ke node itu: dia pause selama node di luar tree dan di-kill saat
node di-free. `get_tree().create_tween()` bikin tween bebas yang terus jalan terlepas dari node mana
pun.

`tween_await(signal)` (4.7+) menahan urutan sampai signal-nya di-emit — berguna buat cutscene dan
dialog. `set_timeout(seconds)` di `AwaitTweener` yang dikembalikan bikin tween lanjut kalau
signal-nya nggak pernah datang.
