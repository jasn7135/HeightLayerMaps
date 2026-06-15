# High Quality Height & Layer Maps

Accurate terrain heightmaps and complete paint layer sets, extracted directly from the games. Every landscape is stitched into a single map and exported in several formats that import cleanly into Unreal Engine and other terrain tools.

![Archive](https://img.shields.io/badge/archive-v2-orange) ![Accuracy](https://img.shields.io/badge/accuracy-100%25%20%7C%201%3A1-brightgreen) ![Formats](https://img.shields.io/badge/formats-PNG%20%7C%20R16%20%7C%20R32%20%7C%20EXR-blue)

This is the second version of my heightmap archive. It replaces my first repository and is being rebuilt and organized properly from the ground up. A lot more heightmaps will be added over time.

These maps are made for serious work. Every heightmap and layer is 100% accurate to the source. The real in game height values, world transform, scale and section layout are kept at 1:1. Nothing is resampled, smoothed or rebuilt by hand. What you import is exactly what shipped in the game.

## What's inside

Each entry is a full landscape stitched together, with all of its streaming tiles merged onto their real grid. It contains both the terrain height and every paint layer.

**Heightmap.** `heightmap.png` (16 bit), `heightmap.r16`, `heightmap.r32` (32 bit float, world Z in centimeters) and `heightmap.exr`.

**Layers.** Every paint and weight layer on the same grid as the heightmap, each as PNG, R16, R32 and EXR.

**info.txt.** The exact Unreal Engine import settings, including resolution, section size, world location and scale, plus notes for World Machine, Gaea and Houdini.

### Currently archived

| Game | Build | Landscapes |
| --- | --- | ---: |
| Fortnite | 9.10 (CL 6573057) | 14 |
| Fortnite | 3.6 (CL 4019403) | 1 |
| Rumbleverse | Season 1 | 2 |

More games and builds are on the way.

## Structure

```
<Game-Build>/
  <LandscapeName>/
    Heightmap/   heightmap.png, heightmap.r16, heightmap.r32, heightmap.exr
    Layers/      <LayerName>/<LayerName>.{png,r16,r32,exr}
    info.txt
```

## Using the maps

In Unreal Engine, open Landscape Mode, go to Manage and choose Import from File, then select `Heightmap/heightmap.png`. Set the landscape actor location, scale and section size from `info.txt`. Import each paint layer as a weightmap in Paint mode. Always import the PNG, because it stores its own resolution. The raw `.r16` and `.r32` files carry no size header.

In World Machine, Gaea or Houdini, load `heightmap.r32` (32 bit float, world Z in centimeters) or `heightmap.r16`. The cell size and dimensions are listed in `info.txt`.

## Contact and requests

If you want a specific game or build added, find a problem, or have a question, open an issue on this repository or reach me through my [GitHub profile](https://github.com/jasn7135). Other ways to contact me are listed there.

## Usage and attribution

These maps are derived from shipped game assets and are shared for preservation, research and personal or creative use. All original game content remains the property of its respective owners.

Maintained by [@jasn7135](https://github.com/jasn7135). First archive (v1): [Fortnite-Heightmaps](https://github.com/jasn7135/Fortnite-Heightmaps).
