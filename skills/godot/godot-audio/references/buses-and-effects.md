# Referensi audio bus & efek (Godot 4.x)

Pendamping mendalam buat `godot-audio`.

## Layout bus

Bus dikonfigurasi di panel **Audio** editor (dock bawah) dan disimpan sebagai resource layout bus
(`default_bus_layout.tres` secara default; diset di Project Settings > Audio).

- **Master** selalu ada dan jadi output akhir. Semua bus lain dirutekan ke Master (atau ke bus lain
  lewat **Send**).
- Tambahkan bus seperti `Music`, `SFX`, `UI`, `Ambience`. Set `bus` di tiap node player buat
  merutekan.
- Per bus: **volume (dB)**, **mute**, **solo**, **bypass effects**, dan rantai efek.

## API AudioServer

```gdscript
var i := AudioServer.get_bus_index("Music")
AudioServer.set_bus_volume_db(i, linear_to_db(0.8))
AudioServer.set_bus_volume_linear(i, 0.8)    # same thing, converts for you
AudioServer.set_bus_mute(i, true)
AudioServer.set_bus_solo(i, true)
AudioServer.get_bus_count()
AudioServer.add_bus(at_position)              # runtime bus creation
AudioServer.set_bus_send(i, "Master")
AudioServer.add_bus_effect(i, AudioEffectReverb.new())
AudioServer.get_bus_effect(i, effect_idx)
AudioServer.set_bus_effect_enabled(i, effect_idx, false)
AudioServer.get_output_latency()
AudioServer.get_time_since_last_mix()
```

Helper volume: `linear_to_db(linear)` dan `db_to_linear(db)`.

## Efek

Tambahkan resource `AudioEffect*` ke bus (editor atau `add_bus_effect`):

- `AudioEffectReverb`, `AudioEffectDelay`, `AudioEffectChorus`, `AudioEffectDistortion`.
- `AudioEffectEQ6/EQ10/EQ21`, `AudioEffectLowPassFilter`, `AudioEffectHighPassFilter`.
- `AudioEffectCompressor`, `AudioEffectHardLimiter` (mastering; `AudioEffectLimiter` yang lama
  udah deprecated).
- `AudioEffectPitchShift`, `AudioEffectSpectrumAnalyzer` (buat visualizer/deteksi beat).
- `AudioEffectCapture` / `AudioEffectRecord` (baca/rekam output bus).

## Side-chain ducking (musik turun di bawah dialog/SFX)

1. Taruh musik di bus `Music` dan tambahkan `AudioEffectCompressor` ke situ.
2. Set **Sidechain** milik compressor ke bus yang kekerasannya harus memicu ducking (mis. `Voice`).
   Saat `Voice` keras, compressor menurunkan `Music`.
3. Tune threshold/ratio/attack/release biar turun dan pulihnya natural. Mulai di sekitar ratio 1.5:
   compressor Godot memotong dB kira-kira dua kali lipat dari arti ratio yang biasa.

## Polyphony dan musik interaktif

- `AudioStreamPolyphonic` — satu player yang bisa memainkan banyak stream tumpang tindih; ambil
  `AudioStreamPlaybackPolyphonic` dari `get_stream_playback()` dan panggil `play_stream(...)`.
- `AudioStreamInteractive` — definisikan clip dan transisi buat musik adaptif yang pindah antar
  bagian sesuai cue (4.3+). `AudioStreamSynchronized` memainkan stem berlapis bareng, dan
  `AudioStreamPlaylist` memainkan daftar stream berurutan atau diacak.
- `AudioStreamRandomizer` — pilih stream/pitch acak tiap play (mantap buat langkah kaki).

## Audio posisional (2D/3D)

- `AudioStreamPlayer2D`: `max_distance`, `attenuation`, `panning_strength`, `area_mask`.
  Sejak 4.7 `area_mask` default-nya `0` di dua player posisional, jadi override bus audio
  `Area2D`/`Area3D` diabaikan sampai kamu centang layer area di mask player.
  Tanpa `AudioListener2D` aktif, titik dengarnya di tengah layar; tambahkan satu dan panggil
  `make_current()` buat dengar dari tempat lain.
- `AudioStreamPlayer3D`: `unit_size`, `max_distance`, `attenuation_model`
  (inverse/inverse-square/log/disabled), `panning_strength`, doppler lewat player atau kamera.
  `Camera3D` jadi listener default; tambahkan `AudioListener3D` buat override.

## Audio prosedural / hasil generate

`AudioStreamGenerator` + `AudioStreamGeneratorPlayback.push_frame(Vector2)` bikin kamu bisa push
sample stereo mentah buat synthesis. Set `mix_rate` dan `buffer_length`; jaga buffer tetap terisi di
`_process` biar nggak underrun.

## Resep sinkron ke beat

```gdscript
const BPM := 120.0
var sec_per_beat := 60.0 / BPM
var last_beat := -1

func _process(_d: float) -> void:
    var t := music.get_playback_position() + AudioServer.get_time_since_last_mix() \
             - AudioServer.get_output_latency()
    var beat := int(t / sec_per_beat)
    if beat != last_beat:
        last_beat = beat
        _on_beat(beat)        # spawn, flash, or step a rhythm here
```
