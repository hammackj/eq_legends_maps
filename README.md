# EverQuest Legends maps

In-game maps for **EverQuest Legends**, covering every zone the client ships. Each map
is drawn from the zone's own geometry, so it matches the zone as built.

## Download

**[Download the latest maps](https://github.com/hammackj/eq_legends_maps/releases/latest/download/eq_legends_maps.zip)** (eq_legends_maps.zip)

Older versions are on the [Releases](https://github.com/hammackj/eq_legends_maps/releases) page.

## Install

1. Find your EverQuest Legends install folder, the one that contains `eqgame.exe`.
   On a default Windows install that's
   `C:\Users\Public\Daybreak Game Company\Installed Games\EverQuest Legends`.
2. Open the `maps` folder inside it.
3. Unzip `eq_legends_maps.zip` there. You should end up with a `maps\hammackj\`
   folder full of `.txt` files.

   Check that there's only one `hammackj` folder level, not
   `maps\eq_legends_maps\hammackj\`. Some unzip tools add an extra folder named
   after the zip.
4. In game, open the map window and choose `hammackj` from its list of map
   folders. If the game was running while you unzipped, change zones or
   restart the game so it loads the new maps.

Your other map packs aren't touched. Each pack lives in its own folder, and
you can switch between them in the map window.

## Update

Download the latest release and unzip it over the old one, replacing the
files. Releases are tagged by date, and each one lists the zones that were
added or removed since the last.

## What's on the maps

- **Base map**: floors, walls and ledges, coloured by height.
- **Layer 1**: named NPCs, quest givers and crafting stations, where they
  have been recorded.
- **Layer 2**: zone lines, labelled with where they go.
- **Layer 3**: zone lines marked by hand while walking the zone.

## How they're made

The maps are generated from the zone files in a EverQuest Legends install, not traced
or copied from other map packs. I build them with my own tools, written with
the help of [Claude](https://claude.ai), Anthropic's AI assistant.

## Problems

Report a wrong or missing map in [Issues](https://github.com/hammackj/eq_legends_maps/issues). Include the zone's
name and where in it the problem is.

These maps aren't affiliated with or endorsed by Daybreak Game Company.
