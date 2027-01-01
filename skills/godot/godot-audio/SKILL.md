---
name: godot-audio
description: >
  Godot 4 audio APIs: AudioStreamPlayer 2D and 3D, the bus layout, AudioServer volume and mute,
  polyphony, looping imports and playback position for beat sync. Use when wiring SFX, music or
  volume sliders in Godot, or a sound is silent, cut off, does not loop or ignores its bus. Not
  for engine-neutral mixing, ducking or adaptive music (`audio-design`).
---

# Godot Audio (4.x)

Mainkan, rutekan, dan kontrol suara lewat node player Godot dan `AudioServer`, lalu buktikan wiring
bus-nya dengan cek headless. Targetnya **Godot 4.8**; cek `config/features` di `project.godot`
dulu.

## Alur kerja

1. **Baca layout bus dulu.** Letaknya di file yang disebut `audio/buses/default_bus_layout` (default
   `res://default_bus_layout.tres`); tiap `bus/N/name` itu satu bus. Nama bus di scene dan kode
   harus persis sama.
2. **Pilih node-nya:** `AudioStreamPlayer` buat musik, UI, dan SFX global;
   `AudioStreamPlayer2D`/`3D` kalau jarak dan panning penting.
3. **Rutekan tiap player** dengan set `bus` (misalnya `&"SFX"`). Tambah bus dengan ngedit file
   layout, dock Audio, atau `AudioServer.add_bus()` saat runtime.
4. **Volume dalam desibel.** Buat slider 0..1 pakai `volume_linear` di player dan
   `AudioServer.set_bus_volume_linear()`, yang ngonversi buat kamu.
5. **Loop itu setting import.** Set loop di import `.ogg`/`.mp3`/`.wav` (atau
   `AudioStreamWAV.loop_mode`), bukan di player.
6. **Verifikasi sebelum selesai** (path relatif terhadap folder skill ini):
   - Jalankan `godot --headless --path <project> --script <this skill>/assets/check_audio_buses.gd`.
     Dia membandingkan pemakaian literal satu baris `bus = "..."` dan `get_bus_index("...")` dengan
     layout bus yang di-load. Komentar dan string lain yang nggak terkait dilewati. Cek terpisah buat
     nama yang dihitung, string multi-baris, dan bus yang dibuat saat permainan.
   - Kalau `godot-nodes-scenes` terpasang, jalankan `python3 ../godot-nodes-scenes/scripts/check_godot_project.py <project>`
     buat nangkep file stream yang hilang.
   - Logic playback bisa dites headless: driver Dummy main secara real time, jadi `playing`,
     `get_playback_position()`, dan `finished` berperilaku benar (lihat
     `godot-gdscript-headless-testing` buat runner-nya). Buat perubahan mix, rekam master bus dengan
     `AudioEffectRecord` di scene test atau dengarkan saat dijalankan beneran. Bandingkan cue pelan
     dengan efek keras yang bunyi bersamaan. Flag playback nggak bisa membuktikan kualitas mix.

## Patterns

### 1. SFX sekali bunyi yang bisa tumpang tindih

```gdscript
@onready var sfx: AudioStreamPlayer = $Sfx   # stream assigned in the scene

func _ready() -> void:
    sfx.max_polyphony = 4                      # default 1: a retrigger cuts the last play

func play_hit() -> void:
    sfx.pitch_scale = randf_range(0.95, 1.05)
    sfx.play()
```

Buat banyak varian, pakai `AudioStreamRandomizer` sebagai stream ketimbang lewat kode.

### 2. Slider volume dan mute buat sebuah bus

```gdscript
func set_bus_volume(bus_name: StringName, value_0_to_1: float) -> void:
    var bus := AudioServer.get_bus_index(bus_name)
    if bus == -1:
        push_error("No audio bus named %s" % bus_name)
        return
    AudioServer.set_bus_mute(bus, value_0_to_1 <= 0.0)   # mute at 0 instead of -inf dB
    if value_0_to_1 > 0.0:
        AudioServer.set_bus_volume_linear(bus, value_0_to_1)
```

### 3. Crossfade antara dua music player

```gdscript
@onready var a: AudioStreamPlayer = $MusicA
@onready var b: AudioStreamPlayer = $MusicB

func crossfade_to(stream: AudioStream, secs := 1.5) -> void:
    b.stream = stream
    b.volume_db = -40.0
    b.play()
    var tw := create_tween().set_parallel(true)
    tw.tween_property(a, "volume_db", -40.0, secs)
    tw.tween_property(b, "volume_db", 0.0, secs)
    tw.chain().tween_callback(a.stop)   # bound to the old player now
    var old := a
    a = b
    b = old
```

### 4. Waktu lagu buat sinkron beat

```gdscript
@onready var music: AudioStreamPlayer = $Music

func song_time() -> float:
    # playback position only updates once per mix; add the time since then, minus latency.
    return music.get_playback_position() + AudioServer.get_time_since_last_mix() \
        - AudioServer.get_output_latency()
```

Bandingkan `song_time()` dengan waktu beat; `audio-design` membahas quantizing dan pre-roll.

## Gotchas

- **Suara main di Master dan nyuekin volume bus-nya** → nama `bus`-nya nggak ada. Godot jatuh ke
  Master tanpa error, membaca balik `player.bus` mengembalikan `Master`, dan `get_bus_index()`
  mengembalikan -1 (pemanggilan `AudioServer` berikutnya dengan -1 nge-print error out-of-bounds).
  Jalankan cek bus.
- **Setengah volume masih keras** → `volume_db = 0.5` itu +0.5 dB. Pakai helper linear atau
  `linear_to_db()`.
- **Volume NaN atau nyangkut setelah fade ke senyap** → `linear_to_db(0.0)` itu `-inf`, dan
  `set_bus_volume_linear(bus, 0.0)` juga menyimpan `-inf`. Mute di nol, seperti di Pattern 2.
- **SFX cepat saling motong** → `max_polyphony` default-nya 1.
- **Musik nggak loop** → loop mati di setting import atau `loop_mode`.
- **Suara 3D senyap** → nggak ada `Camera3D` atau `AudioListener3D` aktif, `max_distance` terlalu
  kecil, atau `unit_size` terlalu rendah buat skala scene.
- **Override bus reverb Area2D/Area3D nggak ngefek (4.7+)** → `area_mask` player posisional sekarang
  default-nya 0. Centang layer area di `area_mask` milik player.
- **Visual sinkron beat melenceng atau jitter** → `get_playback_position()` doang cuma maju sekali
  per chunk mix. Pakai Pattern 4. Run headless melaporkan output latency 0, jadi tune latency di
  device asli.
- **Efek bus, reverb, doppler, atau AudioStreamGenerator senyap cuma di build web** → sejak 4.3
  export web main lewat Web Audio API browser (playback "Sample"), yang melewati semua itu. Set
  `playback_type` player ke Stream, atau `audio/general/default_playback_type.web` buat seluruh
  proyek, dengan konsekuensi latency lebih tinggi.

## References

- Baca `references/buses-and-effects.md` buat format file layout, API `AudioServer` lengkap, daftar
  efek, side-chain compression, `AudioStreamPolyphonic`, `AudioStreamInteractive` dan kawan-kawan,
  setting audio posisional, dan `AudioStreamGenerator`.
- `assets/check_audio_buses.gd` adalah cek bus headless yang dipakai di langkah 6.

## Related skills

- `audio-design`: level mixing, ducking, musik adaptif, dan teknik sinkron beat.
- `godot-ui-control`: slider dan toggle yang manggil Pattern 2.
- `godot-animation`: tween buat fade.
- `godot-gdscript-headless-testing`: menjalankan test playback di CI.

## Version notes

Terakhir diverifikasi: 2026-12-16 di Godot 4.8-stable: `assets/check_audio_buses.gd` lolos test
headless repo, snippet GDScript-nya sudah dicek kompilasi di binary headless 4.8, dengan error cuma
untuk nama yang disediakan proyek kamu, dan catatan di bawah cocok dengan class reference 4.8.

- `volume_linear` di player dan `AudioServer.set_bus_volume_linear()` ada sejak 4.4.
- Export web pakai playback Sample (Web Audio API) secara default sejak 4.3.
- 4.7 mengubah `area_mask` di `AudioStreamPlayer2D`/`3D` jadi default 0 (GH-107679).
- Sumber: [Godot releases](https://github.com/godotengine/godot/releases),
  [Upgrading to Godot 4.7](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.7.html),
  [Audio buses](https://docs.godotengine.org/en/stable/tutorials/audio/audio_buses.html),
  [Exporting for the Web: audio playback](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html),
  [AudioServer](https://docs.godotengine.org/en/stable/classes/class_audioserver.html).
