# Wire shelf: notes for AI agents

One adjustable wire shelf for Blender, that can also be the coil on the back of a fridge. `README.md` explains it to people. This file covers what you need to use or change it.

## Files

| File | What it is |
|---|---|
| `Wire shelf.blend` | One adjustable object |
| `Wire shelf - *.blend` | The ready-made ones, as plain meshes |
| `source/wire_shelf.py` | The node group. **This is the master** |
| `source/build.py` | The ready-made list, and rebuilds every `.blend` here |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Wire shelf.blend", link=False) as (src, dst):
    dst.objects = ["Wire shelf"]
shelf = dst.objects[0]
bpy.context.scene.collection.objects.link(shelf)

modifier = shelf.modifiers["Wire shelf"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Width"]).value = 0.5
getattr(modifier.properties.inputs, ids["Cross bars"]).value = 3
shelf.update_tag()
```

## What to rely on

- **Ready-made objects:** `Shelf 385`, `Shelf 385 with lip`, `Oven rack 580`, `Coil 420`.
- **Origin:** the middle. A shelf lies in XY with its front towards -Y. A coil stands in XZ, and its pipe is centred on Y = 0.
- **Shapes:** `Shelf`, `Coil`.
- **Material slots:** `Metal`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **Objects in the shared files sit in a row,** so set the location after appending.
- **Spacing is a target.** It's adjusted a little so the wires come out even.
- **The pipe of a coil** has bends of half the Pipe spacing, so its height sets how many runs it has.

## Change it

1. Edit `source/wire_shelf.py`, or `READY_MADE` in `source/build.py`. New settings go last.
2. Run `blender -b --factory-startup --python-exit-code 1 -P source/build.py`. It stops if any surface has gaps.
3. Render a shelf and a coil, close up and from a few metres away.
4. Keep object names, setting names and origins the same, because other models depend on them. If one has to change, make it a new major version.

## Rules for changes

- Keep everything CC0. Only add textures or models that are CC0 themselves, and link each one in the readme.
- Say in the readme that AI was used, and name the model.
- Don't put personal details, private project names or folder paths in any file. Blender writes your folder path into every `.blend` it saves, so search the uncompressed file for it before committing.
- Keep each file under 100 MB, which is GitHub's limit.
- Add a line to **Versions** in the readme, change `version` in `asset.json`, and tag the release to match.
- Keep the rest of `asset.json` true. After a rebuild, set each dependency to the version you built with. If you add or remove a texture, change `sources`.
