# Referensi TileSet & terrain (Godot 4.x)

Pendamping mendalam buat `godot-tilemap`.

## Source TileSet

Sebuah `TileSet` berisi satu atau lebih **source**, masing-masing punya `source_id` integer:

- **Atlas source** (`TileSetAtlasSource`) — satu texture yang diiris jadi grid tile. Paling umum.
  Tile dialamatkan dengan `atlas_coords: Vector2i` (kolom, baris).
- **Scene collection source** (`TileSetScenesCollectionSource`) — menaruh scene utuh sebagai tile
  (mis. tile yang merupakan particle emitter). `atlas_coords` selalu `Vector2i(0,0)` dan
  `alternative_tile` yang memilih scene-nya.

Di kode, `set_cell(coords, source_id, atlas_coords, alternative_tile)` mengidentifikasi tile secara
penuh. `alternative_tile` memilih flip/rotasi atau alternative tile yang kamu definisikan.

## Data layer per tile

Dikonfigurasi di editor TileSet; tiap layer berlaku buat semua tile yang kamu isi datanya:

- **Physics layer** — polygon collision per tile. TileSet mendefinisikan indeks layer + collision
  layer/mask; `TileMapLayer.collision_enabled` men-toggle-nya di level node.
- **Navigation layer** — polygon navigasi buat pathfinding. Perlu diingat, docs memperingatkan kalau
  navigasi tile bawaan punya keterbatasan; pertimbangkan bake `NavigationRegion2D` buat map besar.
- **Occlusion layer** — polygon light occluder per tile.
- **Custom data layer** — nilai bernama dan bertipe (`String`, `int`, `bool`, `Vector2`, ...). Baca
  dengan `tile_data.get_custom_data("name")`. Ideal buat metadata gameplay (`is_ladder`,
  `friction`, `damage`, `is_spawn`).

## Terrain (autotiling)

1. Di TileSet, bikin **terrain set** (pilih mode pencocokan: Match Corners and Sides, Match Corners,
   atau Match Sides).
2. Tambahkan satu atau lebih **terrain** ke set itu.
3. Cat **peering bit** terrain ke tepi/sudut tiap tile biar Godot tahu cara tile tersambung.
4. Di tab **Terrains** panel TileMap, gambar dengan **Connect** (otomatis nyambung ke tetangga di
   layer) atau **Path** (nyambung cuma sepanjang goresan saat ini).

Dari kode:

```gdscript
set_cells_terrain_connect(cells, terrain_set, terrain, ignore_empty_terrains)
set_cells_terrain_path(path_cells, terrain_set, terrain, ignore_empty_terrains)
```

Dua-duanya butuh semua kombinasi bit yang diperlukan sudah didefinisikan di TileSet; kombinasi yang
hilang menghasilkan tile placeholder/aneh.

## Konversi koordinat

```gdscript
local_to_map(local_pos: Vector2) -> Vector2i   # pixel (local) -> cell
map_to_local(cell: Vector2i)     -> Vector2     # cell -> centered local pixel pos
get_neighbor_cell(cell, TileSet.CELL_NEIGHBOR_RIGHT_SIDE)
get_surrounding_cells(cell)                     # all edge neighbors
```

Buat koordinat global, bungkus dengan `to_local()` / `to_global()` (method Node2D).

## Y-sorting (kedalaman top-down)

Nyalakan `CanvasItem.y_sort_enabled` di `TileMapLayer` dan set `y_sort_origin` per tile (dan
`y_sort_origin` milik layer) biar tile tinggi dan karakter saling menutupi dengan benar. Optimasi
rendering quadrant dilewati buat layer yang di-Y-sort (tile-nya dikelompokkan berdasarkan Y).

## Override data tile saat runtime

Buat memvariasikan data tile saat runtime tanpa ngedit TileSet bersama, override di subclass
`TileMapLayer`:

```gdscript
extends TileMapLayer

func _use_tile_data_runtime_update(coords: Vector2i) -> bool:
    return get_cell_atlas_coords(coords) == Vector2i(3, 0)   # only these tiles

func _tile_data_runtime_update(coords: Vector2i, tile_data: TileData) -> void:
    # Duplicate sub-resources before editing — they are shared with the TileSet!
    tile_data.modulate = Color(1, 0.6, 0.6)
```

Panggil `notify_runtime_tile_data_update()` kalau hasil `_use_tile_data_runtime_update` harus
berubah. Update ini mahal secara komputasi — batasi ke sedikit tile yang memang butuh.

## Migrasi dari node TileMap

Node `TileMap` deprecated dengan N layer jadi N node `TileMapLayer`. Pilih node-nya, buka panel
bawah TileMap, klik ikon toolbox di pojok kanan atas dan pilih "Extract TileMap layers as individual
TileMapLayer nodes". Setelah diekstrak, update script: buang argumen `layer` di depan pada
pemanggilan cell dan targetkan node `TileMapLayer` yang spesifik.
