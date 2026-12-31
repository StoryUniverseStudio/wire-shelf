# Wire shelf

One adjustable wire shelf for Blender, that can also be the coil on the back of a fridge.

![A white wire fridge shelf, and a black coil of pipe and wires](images/preview.jpg)

- **Two shapes:** a shelf with cross bars, or a coil of pipe with thin wires on both sides
- **Real wires:** every wire is round and modelled, with none painted on
- **Wires fit the size:** change the width and it adds or removes wires, and keeps the spacing even
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Wire shelf.blend`, or append the **Wire shelf** object to your scene. Select it and change the settings in its **Wire shelf** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Metal** goes with [Powder coat](https://github.com/StoryUniverseStudio/powder-coat) for coated wire, or [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel) for bare.

A shelf lies flat and a coil stands up. The origin is in the middle of each. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Shape | Shelf or Coil |
| Width | Side to side |
| Depth | Front to back, or top to bottom for a coil |
| Wire width | The thin wires |
| Frame width | The wire round the edge, or the pipe of a coil |
| Spacing | About how far apart the wires are |
| Cross bars | Under a shelf |
| Pipe spacing | Between the runs of pipe in a coil |
| Corner radius | The corners of a shelf |
| Front lip | Turns the front of the shelf down, or up at the back of a coil |
| Seed | Slightly different wear for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Metal | The material |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "shelf-385:Hero"
```

| Object | Size |
|---|---|
| Shelf 385 | 385 × 280 mm |
| Shelf 385 with lip | The same, with its front turned down 20 mm |
| Oven rack 580 | 580 × 420 mm, with thicker wires |
| Coil 420 | 420 × 460 mm |

Names, sizes and origins match at every level, so you can swap one level for another.

## Where the design comes from

The sizes and wire thicknesses are estimates, from general knowledge of small fridges and ovens. It's made to go with [Mini fridge](https://github.com/StoryUniverseStudio/mini-fridge).

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The pictures use [Powder coat](https://github.com/StoryUniverseStudio/powder-coat).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.0:** finished files are no longer stored here. Their settings are under `presets` in `asset.json`, and [Asset format](https://github.com/StoryUniverseStudio/asset-format) makes them. The script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The adjustable file is the same
- **1.0.0:** first version
