# Backpack body: notes for AI agents

The body, front pocket and zips of an adjustable school backpack for Blender. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Backpack body.blend", link=False) as (src, dst):
    dst.objects = ["Backpack body"]
piece = dst.objects[0]
bpy.context.scene.collection.objects.link(piece)

modifier = piece.modifiers["Backpack body"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Part"]).value = 'Pocket'
getattr(modifier.properties.inputs, ids["Fullness"]).value = 0.8
piece.update_tag()
```

## What to rely on

- **Origin:** the middle of the back edge of the base, for every part. The back panel is at Y = 0, and the pocket is towards -Y.
- **Stand it about 3 mm up.** The cord round the base dips just below Z = 0.
- **Material slots:** `Fabric`, `Lining`, `Base`, `Piping`, `Thread`, `Zip tape`, `Zip coil`, `Zip metal`. **UVs:** `UVMap`, in metres. **Attributes:** `wear` and `cavity`, on points, 0 to 1.
- **It links `Zipper`** from the repository beside it.
- **Faces at Hero:** about 166,000 for the bag, 63,000 for the pocket, 131,000 for its zip and 75,000 for the pocket's. Open, with the lining, they take about 230,000 more.
- Units are metres.

## Known traps

- **Give every part the same settings,** or they won't fit.
- **Main open does nothing with the sliders together.** For a bag that is open wide, use `Slider 1` 0.05 and `Slider 2` 0.95. For the pocket, use `Pocket slider` 0.05.
- **The lining only exists when it's open.** A closed bag is one sheet of cloth, to save faces.
- **Position doesn't turn the bag.** Turn the object to match: -90° round X for its back, and about 100° for its front. [Backpack](https://github.com/StoryUniverseStudio/backpack) works out the exact angle.
- **The two halves meet on a shared line,** at 0.62 of the depth from the back. Below the zip they stay joined.

## Change it

The script is `backpack-body/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Look at the seams and zips close up, full and slouched.
