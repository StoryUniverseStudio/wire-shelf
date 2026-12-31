# Wire shelf: notes for AI agents

One adjustable wire shelf for Blender, that can also be the coil on the back of a fridge. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Wire shelf.blend` | One adjustable object |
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

- **Origin:** the middle. A shelf lies in XY with its front towards -Y. A coil stands in XZ, and its pipe is centred on Y = 0.
- **Shapes:** `Shelf`, `Coil`.
- **Material slots:** `Metal`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **Spacing is a target.** It's adjusted a little so the wires come out even.
- **The pipe of a coil** has bends of half the Pipe spacing, so its height sets how many runs it has.

## Change it

The script is `wire-shelf/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render a shelf and a coil, close up and from a few metres away, at all three detail levels.
