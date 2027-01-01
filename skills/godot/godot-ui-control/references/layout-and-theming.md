# Referensi layout & theming Control (Godot 4.x)

Pendamping mendalam buat `godot-ui-control`.

Contents: anchor dan offset · tipe container · size flag · Theme dan StyleBox · navigasi focus ·
offset transform (4.7+) · joystick sentuh (4.7+) · HUD di atas game · signal umum

## Anchor dan offset

`Control` punya empat anchor (`anchor_left/top/right/bottom`), masing-masing pecahan `0.0–1.0` dari
rect parent, dan empat offset (`offset_left/top/right/bottom`) dalam piksel dari titik anchor.

- Anchor di `(0,0,0,0)` → semua tepi control ngikutin kiri-atas parent; ukurannya murni dari offset
  (ukuran piksel tetap, rata kiri-atas).
- Anchor di `(0,0,1,1)` (Full Rect) → tiap tepi ngikutin sudutnya; control berubah ukuran bareng
  parent. Offset jadi margin.
- Preset center mengeset anchor ke `0.5` dan pakai offset relatif terhadap pusat.

Pakai toolbar Layout di editor, atau di kode
`set_anchors_and_offsets_preset(Control.PRESET_*)` (CENTER, FULL_RECT, TOP_WIDE,
BOTTOM_RIGHT, ...), yang mengeset anchor dan offset sekaligus. Assign `anchor_*` atau
`anchors_preset` saja mempertahankan offset lama, jadi rect-nya nggak nge-snap ke preset.

## Tipe container

| Container | Cara menata child |
|-----------|-------------------|
| `VBoxContainer` / `HBoxContainer` | Ditumpuk vertikal / horizontal |
| `GridContainer` | Grid dengan `columns` |
| `MarginContainer` | Menambah margin (theme constant `margin_*`) |
| `CenterContainer` | Menengahkan satu child di ukuran minimumnya |
| `PanelContainer` | Menggambar stylebox panel di belakang satu child |
| `ScrollContainer` | Scroll konten yang kebesaran |
| `TabContainer` | Halaman ber-tab |
| `AspectRatioContainer` | Menjaga aspect ratio child |
| `SplitContainer` (H/V) | Pembatas yang bisa digeser antara dua child |
| `FlowContainer` (H/V) | Membungkus child seperti teks |

Container mengabaikan anchor/posisi child dan sebagai gantinya pakai **size flag**.

## Size flag

```gdscript
size_flags_horizontal / size_flags_vertical:
  SIZE_FILL            # fill assigned space
  SIZE_EXPAND          # claim extra space (combine with FILL: SIZE_EXPAND_FILL)
  SIZE_SHRINK_BEGIN    # shrink to min, align to start
  SIZE_SHRINK_CENTER   # shrink to min, centered
  SIZE_SHRINK_END      # shrink to min, align to end
size_flags_stretch_ratio = 2.0   # relative share of expand space among siblings
```

## Theme dan StyleBox

Resource `Theme` memetakan (tipe control, nama properti) → nilai. Jenis properti: `color`,
`constant`, `font`, `font_size`, `icon`, `stylebox`.

```gdscript
var theme := Theme.new()
theme.set_color("font_color", "Button", Color.WHITE)
theme.set_font_size("font_size", "Button", 18)
var sb := StyleBoxFlat.new()
sb.bg_color = Color(0.1, 0.1, 0.15)
sb.set_corner_radius_all(8)
sb.set_content_margin_all(12)
theme.set_stylebox("normal", "Button", sb)
control.theme = theme        # inherited by the whole subtree
```

Override per node (menang atas Theme warisan):

```gdscript
add_theme_color_override("font_color", Color.RED)
add_theme_font_size_override("font_size", 24)
add_theme_stylebox_override("panel", my_stylebox)
add_theme_constant_override("separation", 16)   # e.g. VBox spacing
remove_theme_color_override("font_color")
```

`StyleBoxFlat` (warna solid, border, sudut, bayangan), `StyleBoxTexture` (texture 9-patch), dan
`StyleBoxEmpty` mencakup kebanyakan kebutuhan.

## Navigasi focus (keyboard / gamepad)

```gdscript
control.focus_mode = Control.FOCUS_ALL        # also FOCUS_NONE, FOCUS_CLICK (mouse only),
                                              # FOCUS_ACCESSIBILITY (screen readers only)
control.grab_focus()
# Explicit neighbors (NodePaths) override automatic geometry-based neighbor finding:
control.focus_neighbor_bottom = next_button.get_path()
control.focus_next = other.get_path()         # Tab order
```

Input action UI bawaan (`ui_up/down/left/right/accept/cancel/focus_next`) menggerakkan focus; dari
sananya sudah dipetakan ke tombol panah, Enter, dan D-pad/tombol depan gamepad.

## Offset transform (4.7+)

Container menimpa `position`, `rotation`, dan `scale` child-nya tiap re-sort. Buat animasi di dalam
container, nyalakan `offset_transform_enabled` dan tween `offset_transform_position` / `_rotation` /
`_scale` (pivot: `offset_transform_pivot_ratio`, default di tengah). Dengan
`offset_transform_visual_only = true` (default), input tetap kena rect yang belum ditransformasi.

## Joystick sentuh (4.7+)

`VirtualJoystick` itu `Control` bawaan buat touchscreen. Set `joystick_mode` (`JOYSTICK_FIXED`,
`JOYSTICK_DYNAMIC`, `JOYSTICK_FOLLOWING`) dan input action `action_left/right/up/down` yang
ditekannya, lalu baca gerakan dengan `Input.get_vector()` seperti gamepad.

## HUD di atas game

Taruh UI HUD di bawah `CanvasLayer` biar di-render di atas dan lepas dari kamera game yang bergerak.
`Control` yang diset Full Rect di dalam CanvasLayer mengisi viewport terlepas dari scroll world.

## Signal umum

- `Button.pressed`, `Button.toggled(toggled_on)`, `Button.button_down/up`.
- `LineEdit.text_submitted(text)`, `text_changed(text)`.
- `Slider/SpinBox.value_changed(value)`.
- `ItemList.item_selected(index)`, `OptionButton.item_selected(index)`.
- `Control.gui_input(event)` buat penanganan klik/drag custom.
