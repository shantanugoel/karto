# Karto

Turn any place on Earth into DFM-verified, multi-color 3D-printable relief maps.

[![Watch Karto Launch Video](docs/screenshots/video-poster.jpg)](https://github.com/shantanugoel/karto/releases/download/v0.1.0/karto-launch-16x9.mp4)

**[Watch the 1080p 60fps launch showcase (with audio)](https://github.com/shantanugoel/karto/releases/download/v0.1.0/karto-launch-16x9.mp4)**

## Highlights

- **Search & frame anywhere:** Live type-ahead Nominatim search, interactive pan/rotate/zoom map viewport, city presets, landmark pins, and freeform or boundary cutout masks.
- **Real-world geometry:** Combines OpenStreetMap buildings, roads, parks, and water with Mapzen Terrarium DEM elevation relief for hills and coastlines.
- **Bambu AMS multi-color ready:** Exports compressed multi-color `.3mf` plates with instant palette recoloring (`Architect`, `Terracotta`, `Carto`, `Nordic`, `Topo`, `Mono`), plus binary `.stl` and filament-swap guides.
- **DFM-verified solids:** Every build runs through an independent mesh verifier checking watertightness, 2-manifold edges/vertices, zero overhangs over 45 degrees, single shell, grounding at `z = 0`, and bed fit.
- **Multiple print formats:** Plaques, coasters, borderless cutouts, and seamless 2x2 wall murals, with granular road-level toggles and an optional embossed title/subtitle nameplate.
- **Built in Blood:** Native macOS desktop Studio UI plus a scriptable CLI, with pure geometry and rendering packages isolated from I/O via typed effects.

## Screenshots

![Karto Studio Map Selector](docs/screenshots/studio-map.jpg)

| Midtown NYC (`Terracotta`) | Venice (`Carto`) |
| --- | --- |
| ![Midtown NYC 3D Preview](docs/screenshots/studio-nyc-3d.jpg) | ![Venice 3D Preview](docs/screenshots/studio-venice-3d.jpg) |
| **San Francisco (`Topo`)** | **Layer-by-Layer Z-Cut Inspector** |
| ![San Francisco 3D Preview](docs/screenshots/studio-sf-3d.jpg) | ![Z-Cut Layer Inspector](docs/screenshots/studio-zcut.jpg) |

## Quick Start

Requires the [Blood](https://github.com/anomalyco/blood) compiler (`blood 0.0.25`).

```sh
blood build app.main --release -o ./mapto3d
```

Launch the desktop app:

```sh
./mapto3d
```

Or generate from the CLI:

```sh
# Offline demo city (no network required)
./mapto3d generate --demo --title "DEMO CITY" --out demo.stl --preview demo.ppm

# Real location with multi-color Bambu AMS .3MF export
./mapto3d generate --place "Shibuya, Tokyo" --radius 400 --size 180 \
  --title "SHIBUYA" --theme arch --3mf shibuya.3mf --out shibuya.stl

# Independently inspect any STL for printability
./mapto3d inspect shibuya.stl
```

Run `./mapto3d --help` for the full list of shapes, road toggles, masking, terrain, and tiling flags.

## Architecture & Data

See [ARCHITECTURE.md](ARCHITECTURE.md) for the package layout, typed effect boundaries, heightfield sanitization, and manifold meshing invariants.

Map and elevation data come from OpenStreetMap (via Overpass and Nominatim) and Mapzen Terrarium DEM tiles.
