---
name: godot-tilemap
description: >
  Godot 4 tile maps with TileMapLayer and TileSet: atlas sources, data layers, terrain
  autotiling and set_cell or local_to_map at runtime. Use for 2D tile levels in Godot, tiles with
  no collision, a click on the wrong cell or porting a deprecated TileMap. Not for Unity
  (`unity-tilemap-2d`), tile art (`create-game-assets`) or generation (`procedural-gen`).
---

# Godot TileMap (4.x TileMapLayer)

Susun level tile dengan `TileMapLayer` + `TileSet`, pasang collision dan data per tile, autotile
dengan terrain, dan edit cell saat runtime. Targetnya **Godot 4.8**, di mana `TileMapLayer`
menggantikan node `TileMap` yang deprecated (lihat Version notes).

## Kapan dipakai

- Level 2D di grid tile, konfigurasi `TileSet` (collision, navigation, custom data, terrain), atau
  baca/tulis tile dari kode.
- Migrasi node `TileMap` (satu node, banyak layer) ke node `TileMapLayer`.

**Kapan *nggak* dipakai:** menggerakkan player di atas tile → `godot-2d-movement`; body dan raycast
umum → `godot-physics`; algoritma generasi → `procedural-gen`; praktik desain level →
`level-design`; grid 3D → `godot-3d-essentials` (GridMap).

## Alur kerja

1. **Satu `TileMapLayer` per layer** (background, dinding, foreground), dikelompokkan di bawah
   `Node2D`. Semua layer berbagi satu `TileSet` yang disimpan sebagai `.tres` eksternal.
2. **Bangun TileSet.** Kalau ada editor tersambung, pakai panel TileSet. Kalau nggak, generate
   `.tres` dengan tool script headless (Pattern 1). Baca balik source ID, atlas coordinate, dan nama
   layer buat memverifikasi resource yang tersimpan.
3. **Tambahkan data layer di TileSet**: physics layer (polygon collision plus bit layer/mask-nya),
   navigation layer, occlusion, dan custom data layer bertipe (`damage: int`, `is_ladder: bool`).
4. **Taruh tile dari kode** dengan `set_cell`, `set_cells_terrain_connect`, atau
   `set_cells_terrain_path`. Cell di `.tscn` itu byte array `tile_map_data` yang di-encode. Pakai
   generator script atau alat gambar di editor.
5. **Collision/navigation per layer** nyala secara default (`collision_enabled` /
   `navigation_enabled` = `true` di tiap `TileMapLayer`); matikan di layer dekoratif yang nggak
   perlu tabrakan atau membawa navigasi.
6. **Cek sebelum selesai.**
   - Jalankan `scripts/check_godot_project.py <project-dir>` dari skill `godot-nodes-scenes` buat
     nangkep `.tres` TileSet yang path texture atau script-nya rusak.
   - Buktikan tile-nya berperilaku benar dengan test headless (Pattern 4): di checkout baru jalankan
     `godot --headless --path . --import` dulu biar texture tile ke-import, lalu
     `godot --headless --path . --script res://tests/test_tiles.gd`, dan baca exit code-nya. Buat cek
     visual pakai `godot --path . --debug-collisions` dan periksa sambungan serta bentuk dinding.
     Kalau nggak ada editor, laporkan cek mana yang jalan dan tile mana yang masih butuh test di
     engine.

## Patterns

### 1. Generate `.tres` TileSet lewat kode

```gdscript
# res://tools/make_tileset.gd
# Run: godot --headless --path . --script res://tools/make_tileset.gd
extends SceneTree

func _initialize() -> void:
    var tile_set := TileSet.new()
    tile_set.tile_size = Vector2i(16, 16)
    tile_set.add_physics_layer()
    tile_set.set_physics_layer_collision_layer(0, 1 << 1)   # bit 2 ("walls")
    tile_set.add_custom_data_layer()
    tile_set.set_custom_data_layer_name(0, "damage")
    tile_set.set_custom_data_layer_type(0, TYPE_INT)

    var atlas := TileSetAtlasSource.new()
    atlas.texture = load("res://art/tiles.png")
    atlas.texture_region_size = Vector2i(16, 16)
    tile_set.add_source(atlas, 0)                  # add before creating tiles
    atlas.create_tile(Vector2i(2, 1))              # column 2, row 1 of the texture
    var wall := atlas.get_tile_data(Vector2i(2, 1), 0)
    wall.add_collision_polygon(0)
    wall.set_collision_polygon_points(0, 0, PackedVector2Array([
        Vector2(-8, -8), Vector2(8, -8), Vector2(8, 8), Vector2(-8, 8)]))  # cell-centred
    wall.set_custom_data("damage", 0)

    var err := ResourceSaver.save(tile_set, "res://tiles/world_tileset.tres")
    print("saved tileset: ", error_string(err))
    quit(0 if err == OK else 1)
```

Tambahkan source ke TileSet sebelum `create_tile`, biar data tile-nya tahu physics layer dan custom
data layer milik TileSet. Titik polygon relatif terhadap pusat cell.

### 2. Posisi mouse ke cell, lalu baca custom data

```gdscript
extends TileMapLayer

func _unhandled_input(event: InputEvent) -> void:
    if event is InputEventMouseButton and event.pressed:
        # event.position is in viewport pixels and ignores Camera2D scroll/zoom.
        var local_event := make_input_local(event) as InputEventMouseButton
        var cell := local_to_map(local_event.position)
        var data := get_cell_tile_data(cell)       # TileData or null
        if data:
            var dmg: int = data.get_custom_data("damage")
            print("Cell %s deals %d damage" % [cell, dmg])
```

### 3. Taruh, hapus, dan autotile saat runtime

```gdscript
func place_wall(cell: Vector2i) -> void:
    set_cell(cell, 0, Vector2i(2, 1))     # source 0, atlas tile at column 2, row 1

func dig(cell: Vector2i) -> void:
    erase_cell(cell)                      # same as set_cell(cell, -1)

func fill_with_grass(cells: Array[Vector2i]) -> void:
    set_cells_terrain_connect(cells, 0, 0, true)   # terrain set 0, terrain 0
```

### 4. Test headless: dinding yang ditaruh punya collision dan data

```gdscript
# res://tests/test_tiles.gd
extends SceneTree

func _initialize() -> void:
    var layer := TileMapLayer.new()
    layer.tile_set = load("res://tiles/world_tileset.tres")
    root.add_child(layer)
    layer.set_cell(Vector2i(0, 0), 0, Vector2i(2, 1))
    var data := layer.get_cell_tile_data(Vector2i(0, 0))
    var failed := 0
    if data == null:
        failed += 1
        push_error("wall tile missing: wrong source id or atlas coords?")
    elif data.get_collision_polygons_count(0) == 0:
        failed += 1
        push_error("wall tile has no collision polygon on physics layer 0")
    print("Results: %d failed" % failed)
    quit(1 if failed > 0 else 0)
```

## Gotchas

- **Node `TileMap` deprecated sejak 4.3.** Pakai satu `TileMapLayer` per layer. Pemanggilan lama
  dengan argumen `layer` di depan (`set_cell(layer, ...)`) nggak berlaku buat `TileMapLayer`.
- **`local_to_map` butuh koordinat lokal layer.** Konversi posisi world dengan `to_local(...)` dulu.
  `position` dari event mouse dalam piksel viewport, jadi langsung salah begitu `Camera2D` scroll
  atau zoom; pakai `make_input_local(event)` atau `get_local_mouse_position()`.
- **`get_cell_tile_data` mengembalikan `null`** buat cell kosong dan source non-atlas; cek dulu
  sebelum `get_custom_data`.
- **Custom data itu bertipe dan bernama.** Baca nama layer yang nggak ada bakal error; definisikan
  layer-nya di TileSet dulu.
- **"Cannot create tile. The tile is outside the texture..."** → atlas-nya belum punya texture,
  koordinatnya di luar texture, atau udah ada tile yang nempatin ruang itu. Set `texture` dan
  `texture_region_size` sebelum `create_tile`.
- **Terrain butuh semua kombinasi didefinisikan.** `set_cells_terrain_connect` menaruh tile aneh
  atau placeholder kalau peering bit di TileSet belum lengkap.
- **Edit saat runtime di-batch** ke akhir frame. Panggil `update_internals()` cuma kalau harus
  langsung baca internal yang udah di-update (mahal di dalam loop).
- **Collision nggak jalan?** Cek `collision_enabled` di layer, tile punya polygon di physics layer,
  dan bit physics layer cocok dengan mask body kamu.

## References

- Baca `references/tileset-and-terrains.md` kalau butuh source atlas vs scene-collection, tipe data
  layer per tile, mode dan painting terrain set, helper koordinat, Y-sorting, override data tile
  saat runtime, atau langkah migrasi TileMap ke TileMapLayer.

## Related skills

- `godot-2d-movement` buat karakter yang jalan di atas tile ini.
- `godot-physics` buat collision layer/mask yang diikuti collision tile.
- `procedural-gen` buat generate layout cell.
- `create-game-assets` buat gambar tile sheet.
- `level-design` / `roguelike` buat praktik desain dan genre berbasis grid.

## Version notes

Terakhir diverifikasi: 2026-12-16 terhadap Godot 4.8-stable: catatan di bawah cocok dengan class
reference 4.8, dan snippet GDScript-nya sudah dicek kompilasi di binary headless 4.8, dengan error
cuma untuk nama yang disediakan proyek kamu (cheat sheet API dicek nama per nama terhadap class
reference 4.8).

- `TileMap` udah deprecated dan digantikan `TileMapLayer` sejak 4.3.
- `TileMapLayer.tile_map_data` disimpan sebagai `PackedByteArray` di scene.

Sumber: [TileMapLayer @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/modules/tilemap/doc_classes/TileMapLayer.xml),
[TileSet @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/modules/tilemap/doc_classes/TileSet.xml),
[TileSetAtlasSource @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/modules/tilemap/doc_classes/TileSetAtlasSource.xml),
[tile_map_layer.cpp @ 4.8-stable](https://github.com/godotengine/godot/blob/4.8-stable/modules/tilemap/tile_map_layer.cpp),
[Using TileMaps](https://docs.godotengine.org/en/stable/tutorials/2d/using_tilemaps.html).
