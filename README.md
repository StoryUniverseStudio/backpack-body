# Backpack body

The body, front pocket and zips of an adjustable school backpack for Blender.

![A navy school backpack without its straps, with a tan suede base](images/preview.jpg)

- **Four parts in one model:** the main bag, the front pocket and their two zips. Pick one with **Part**
- **It opens:** the bag and the pocket unzip and fold down, and the teeth stay on their own side
- **Finished inside:** a lining, bound seams and a flat sleeve for papers, with room for books
- **Full or empty,** standing, lying down or hanging up
- **Close-up ready:** cord in the seams, rows of stitches, soft creases and coil zips
- **Any size,** with rounder or squarer corners
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Backpack body.blend`, or append the **Backpack body** object to your scene. Select it and change the settings in its **Backpack body** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Fabric** and **Lining** go with [Coated fabric](https://github.com/StoryUniverseStudio/coated-fabric), **Base** with [Suede](https://github.com/StoryUniverseStudio/suede), **Piping**, **Thread** and **Zip tape** with [Nylon webbing](https://github.com/StoryUniverseStudio/nylon-webbing), **Zip coil** with [Plastic](https://github.com/StoryUniverseStudio/plastic) and **Zip metal** with [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

It stands on its origin, with its back at Y = 0 and its pocket towards -Y. It uses [Zipper](https://github.com/StoryUniverseStudio/zipper), so that folder has to sit beside this one. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Part | Main, Pocket, Main zip or Pocket zip |
| Width, Height, Depth | The size of the bag, without the pocket |
| Top corners, Bottom corners | How round they are |
| Base height | The part covered in the second material. 0 for none |
| Pocket width, Pocket height, Pocket depth, Pocket from | The front pocket, and how high it starts |
| Fullness | How far the sides bulge |
| Slouch | How much the top sinks and leans |
| Wrinkles | How creased the cloth is |
| Zip width, Slider 1, Slider 2 | The zips |
| Main open | How far the front folds down. It opens between the two sliders, so move those apart too |
| Pocket open, Pocket slider | The same for the pocket. It opens from its slider to the end |
| Sleeve | The flat sleeve inside |
| Position | Standing, On its back, On its front or Hanging. It changes how the cloth sags, and doesn't turn the bag |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed places, for materials that show wear |
| Fabric, Lining, Base, Piping, Thread, Zip tape, Zip coil, Zip metal | The materials |
| Detail | Hero, Standard or Background |

For a finished bag with straps, use [Backpack](https://github.com/StoryUniverseStudio/backpack).

![Looking down into the open bag, with a grey lining and a sleeve](images/open.jpg)

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "backpack-main:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Backpack main | 349 × 196 × 435 mm | The bag itself |
| Backpack pocket | 282 × 94 × 242 mm | The front pocket |
| Backpack main zip | 359 × 49 × 286 mm | Goes over the top |
| Backpack pocket zip | 293 × 34 × 123 mm | Goes over the pocket |

## Where the design comes from

The overall size is close to shop listings of a classic 25 litre school pack, about 42 × 33 × 22 cm. Everything else is an estimate.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Coated fabric](https://github.com/StoryUniverseStudio/coated-fabric), [Suede](https://github.com/StoryUniverseStudio/suede), [Nylon webbing](https://github.com/StoryUniverseStudio/nylon-webbing), [Plastic](https://github.com/StoryUniverseStudio/plastic) and [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.1:** uses the newest parts, whose flat faces now look flat at Background. Hero and Standard are the same as before
- **1.1.0:** the bag and pocket open, with a lining and a sleeve inside. **Position** makes the cloth sag for lying down or hanging. The pocket zip goes further down the sides, and small creases at the bottom corners are gone. New settings start off, and there is one new material, **Lining**
- **1.0.0:** first version
