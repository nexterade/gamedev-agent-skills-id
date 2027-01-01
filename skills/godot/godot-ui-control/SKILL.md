---
name: godot-ui-control
description: >
  Godot 4 Control-node API for menus and HUDs: anchors, Containers, Theme and StyleBox, focus
  neighbours and stretch settings, with a headless layout check. Use when Godot UI overlaps or
  drifts on resize, buttons ignore the gamepad, or an invisible panel swallows clicks. Not for
  screen flow between menus (`game-ui-ux`) or rebinding (`input-systems`).
---

# Godot UI / Control nodes (4.x)

Tata UI responsif dengan anchor `Control` dan node `Container`, gayakan dengan `Theme`, bikin bisa
dinavigasi pakai keyboard dan gamepad, dan buktikan layout-nya bertahan di lebih dari satu ukuran
layar. Targetnya **Godot 4.8** (lihat Version notes). Buat desain lintas layar, misalnya
mengembalikan focus setelah menutup settings, lihat `game-ui-ux`.

## Kapan dipakai

- HUD, menu, inventory, kotak dialog, atau layar settings yang dibangun dari node `Control`; UI yang
  harus menyesuaikan ukuran window; theming; navigasi focus buat controller/keyboard.

**Kapan *nggak* dipakai:** `Node2D`/sprite di dalam world → `godot-nodes-scenes`; tween UI →
`godot-animation`; rebinding → `input-systems`; tangan kartu dan kotak teks VN →
`card-game` / `visual-novel`.

## Alur kerja

1. **Baca setting stretch dulu.** `[display]` di `project.godot` menyimpan
   `window/size/viewport_width`/`viewport_height` (ukuran dasar, default 1152x648),
   `window/stretch/mode` (`canvas_items` pilihan umum buat game yang berat di UI), dan
   `window/stretch/aspect` (`expand` bikin UI bisa pakai lebar atau tinggi ekstra). Bug layout di
   layar lain biasanya berawal dari sini.
2. **Pakai node `Control` buat UI**, bukan `Node2D`, dan taruh HUD di bawah `CanvasLayer` biar
   kamera game nggak menggesernya.
3. **Anchor panel level atas; biarkan Container yang nata child-nya.** Di luar container, set anchor
   pakai preset (`set_anchors_and_offsets_preset()`). Di dalam `VBoxContainer`, `HBoxContainer`,
   `GridContainer`, atau `MarginContainer`, container yang pegang posisi dan ukuran; arahkan dengan
   `size_flags_*`. Di `.tscn`, panel Full Rect bentuknya:

   ```ini
   [node name="PauseMenu" type="Control"]
   anchors_preset = 15
   anchor_right = 1.0
   anchor_bottom = 1.0
   grow_horizontal = 2
   grow_vertical = 2
   ```

   Biarkan baris `layout_mode` apa pun yang ditulis Godot; itu mencatat apakah node digerakkan
   anchor atau container parent.
4. **Gayakan dengan satu `Theme`.** Set theme seluruh proyek dengan
   `gui/theme/custom="res://ui/theme.tres"` di `project.godot`, atau assign `theme` di Control
   paling atas; child mewarisinya. Pakai `add_theme_*_override` per node cuma buat pengecualian.
5. **Sambungkan focus.** Kasih focus ke tombol pertama saat menu kebuka (`grab_focus()`), biarkan
   `focus_mode = FOCUS_ALL` di apa pun yang harus bisa dijangkau gamepad, dan set `focus_neighbor_*`
   cuma di tempat tebakan geometri otomatisnya salah.
6. **Connect signal** (`pressed`, `toggled`, `text_submitted`, `value_changed`).
7. **Cek sebelum selesai.**
   - Jalankan test layout (Pattern 4) secara headless:
     `godot --headless --path . --script res://tests/test_ui_layout.gd` dan baca exit code-nya. Dia
     menandai control yang terdorong keluar layar dan menu tanpa focus, di tiap ukuran.
   - Jalankan `scripts/check_godot_project.py <project-dir>` dari skill `godot-nodes-scenes` kalau
     kamu ngedit file `.tscn`/`.tres` (theme, StyleBox, font).
   - Buat gambar, di mesin dengan GPU (bukan `--headless`), tangkap frame dan lihat. Movie Maker
     ngambil ukuran frame dari Window Width/Height Override, bukan `--resolution`, dan memotong
     bentuk window lain biar pas. Taruh ukurannya di `override.cfg` di sebelah `project.godot`
     (`[display]`, `window/size/window_width_override=2560`,
     `window/size/window_height_override=1080`), jalankan
     `godot --path . --write-movie $OUT/menu.png --quit-after 3 --scene res://ui/main_menu.tscn`
     (dia menulis PNG bernomor di sebelah path itu), ulangi di 1280x720, lalu hapus `override.cfg`.
   - Uji focus di Play mode pakai `ui_down`, `ui_right`, dan `ui_accept` sesuai kebutuhan. Buka dan
     tutup sebuah modal, lalu cek `gui_get_focus_owner()` di viewport. Action yang direkam ngetes
     perilaku menu. Laporkan hardware apa pun yang belum dites.

## Patterns

### 1. Full Rect dari kode (anchor *dan* offset)

```gdscript
extends Control

func _ready() -> void:
    # Setting only anchors (or `anchors_preset`) keeps the old offsets, so the rect
    # would not snap to the preset. This moves anchors AND resets offsets.
    set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
```

### 2. Menu dari container, dengan focus awal

```gdscript
extends VBoxContainer    # children stack vertically, auto-sized

func _ready() -> void:
    for child in get_children():
        if child is Button:
            child.pressed.connect(_on_button_pressed.bind(child.name))
    # Give the first button focus so a gamepad can navigate immediately.
    if get_child_count() > 0:
        (get_child(0) as Control).grab_focus()

func _on_button_pressed(which: StringName) -> void:
    match which:
        "PlayButton":  get_tree().change_scene_to_file("res://game.tscn")
        "QuitButton":  get_tree().quit()
```

### 3. Satu child ngambil ruang sisa

```gdscript
func _ready() -> void:
    $Label.size_flags_horizontal = Control.SIZE_SHRINK_BEGIN
    $Spacer.size_flags_horizontal = Control.SIZE_EXPAND_FILL   # grows to fill
```

### 4. Test layout headless di beberapa ukuran

```gdscript
# res://tests/test_ui_layout.gd
extends SceneTree

# The sizes the UI really gets. With stretch mode canvas_items and aspect "expand",
# a 2560x1080 window on a 1152x648 base gives the UI 1536x648, not 2560x1080.
const SIZES: Array[Vector2i] = [Vector2i(1152, 648), Vector2i(1536, 648), Vector2i(1152, 864)]

func _initialize() -> void:
    var failed := 0
    for size in SIZES:
        var vp := SubViewport.new()
        vp.size = size
        root.add_child(vp)
        var ui: Control = load("res://ui/main_menu.tscn").instantiate()
        vp.add_child(ui)
        await process_frame
        await process_frame                      # containers re-sort a frame later
        var screen := Rect2(Vector2.ZERO, Vector2(size))
        for node in ui.find_children("*", "Control", true, false):
            var c := node as Control
            if c.is_visible_in_tree() and not screen.encloses(c.get_global_rect()):
                failed += 1
                push_error("%s off-screen at %s: %s" % [ui.get_path_to(c), size, c.get_global_rect()])
        if vp.gui_get_focus_owner() == null:
            failed += 1
            push_error("nothing has focus at %s, so a gamepad cannot navigate" % size)
        vp.free()
    print("Results: %d failed" % failed)
    quit(1 if failed > 0 else 0)
```

Child dari `ScrollContainer` memang dimaksudkan melebihi batasnya; lewati (atau cek container-nya
aja) kalau menunya bisa di-scroll.

## Gotchas

- **Nyampur posisi manual dengan Container.** Child container nggak bisa mempertahankan posisi atau
  anchor sendiri; container menimpanya tiap sort. Buat menggeser, memutar, atau men-scale satu
  (efek hover), set `offset_transform_enabled = true` dan pakai
  `offset_transform_position`/`_rotation`/`_scale`, yang nggak diganggu container.
- **Anchor vs offset.** Anchor itu pecahan dari parent; offset itu piksel dari titik anchor.
  Memposisikan dengan anchor di 0 bikin UI nyuekin ukuran window.
- **UI di bawah `Node2D`** nggak dapet theme, anchor, atau focus dengan benar. Simpan UI di subtree
  `Control`, di bawah `CanvasLayer` buat HUD.
- **Gamepad nggak ngefek** → nggak ada yang punya focus. Panggil `grab_focus()` saat layar kebuka;
  `Control` polos default-nya `FOCUS_NONE`, `FOCUS_CLICK` khusus mouse, dan `grab_focus()` di
  control `FOCUS_NONE` cuma nge-print warning.
- **Panel full-rect tak terlihat nelan klik** → `mouse_filter`-nya `STOP`. Set
  `MOUSE_FILTER_IGNORE` di panel dekoratif dan root HUD.
- **Bagus di editor, sempit atau keluar layar di ultrawide atau 4:3** → `aspect` stretch-nya `keep`
  (bar hitam) atau panel di-anchor ke pojok padahal harusnya ngikutin tepi. Tes ukuran yang
  benar-benar didapat UI (Pattern 4).
- **Theme vs override.** Pemanggilan `add_theme_*_override` per node mengalahkan `Theme` warisan;
  kebanyakan itu menggagalkan theming terpusat dan bikin restyling lambat.
- **Properti `rect_*` diganti nama.** `rect_size`/`rect_position`/`rect_min_size` milik Godot 3
  sekarang `size`/`position`/`custom_minimum_size`.

## References

- Baca `references/layout-and-theming.md` kalau butuh matematika anchor/offset, semua tipe
  Container, nilai size flag, cara bikin Theme dan StyleBox lewat kode, wiring focus neighbour,
  offset transform, `VirtualJoystick` bawaan, atau signal Control yang umum.

## Related skills

- `game-ui-ux` buat aturan netral engine: scaling, safe area, alur focus, tumpukan layar.
- `godot-animation` buat transisi UI berbasis Tween.
- `godot-signals-groups` buat menyambungkan event UI ke logic game.
- `input-systems` buat input yang bisa di-rebind dan focus multi-device.
- `card-game` / `visual-novel` buat template genre yang berat di UI.

## Version notes

[Migrasi Godot 4.8](https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.8.html)

Proyek baru default-nya pakai navigasi focus Balloon. Cek `gui/common/auto_focus_strategy` sebelum
membandingkan menu hasil upgrade dengan yang baru. Tes jalur keyboard dan gamepad. Alt+Enter
sekarang dipetakan ke `ui_toggle_fullscreen`. Buang handler fullscreen dobel atau matikan
`display/window/size/enable_toggle_fullscreen_shortcut` kalau kamu butuh handler sendiri.

Terakhir diverifikasi: 2026-12-16 terhadap Godot 4.8-stable: catatan di bawah cocok dengan class
reference 4.8, `main.cpp`, dan `--help`, dan snippet GDScript-nya sudah dicek kompilasi di binary
headless 4.8, dengan error cuma untuk nama yang disediakan proyek kamu (cheat sheet API dicek nama
per nama terhadap class reference 4.8).

- `Control.offset_transform_*` dan node `VirtualJoystick` baru di 4.7.
- Ukuran dasar default 1152x648 dan stretch mode default `disabled`, aspect `keep`.
- `--write-movie` dengan path `.png` menulis urutan gambar (`menu00000000.png`, ...). Ukuran
  frame-nya ukuran dasar, diganti Window Width/Height Override kecuali stretch mode-nya `viewport`.
  `--resolution` cuma mengatur ukuran window, dan Movie Maker memotong serta men-scale window yang
  bentuknya beda ke ukuran frame (`main.cpp`, `movie_writer.cpp`). Di 4.8,
  `--resolution 2560x1080` menghasilkan frame 1152x648 dengan tepi kanan terpotong, dan
  `override.cfg` berisi override menghasilkan frame 2560x1080.

Sumber: [Control @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/doc/classes/Control.xml),
[ProjectSettings @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/doc/classes/ProjectSettings.xml),
[main.cpp @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/main/main.cpp),
[movie_writer.cpp @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/servers/movie_writer/movie_writer.cpp),
[Multiple resolutions](https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html),
[Godot 4.7 release](https://godotengine.org/releases/4.7).
