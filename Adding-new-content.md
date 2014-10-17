# Adding a new terrain tile

A terrain tile has five primary components:

 * a name
 * an image that visually represents the tile on the map
 * a short identifier used to refer to the tile type in map files
 * a list of terrain properties strings
 * a `#RRGGBB` (or just `#RGB`) color string used to represent the terrain on the minimap

A terrain tile can either be a *base* tile or an *overlay* tile. Every space must have a base, but may or may not have an overlay. In map files, spaces are expressed as a stand-alone identifier (like `Bs`, for base-only spaces) or two identifiers joined by a caret (like `Bs^Ov`, for base-plus-overlay spaces).

To add a new tile type, simply add a new property to either `Terrain.bases` or `Terrain.overlay` in `/static/shared/terrain.js`. The property listing should be formatted like

    MY_TILE: {
      symbol: "Mt",
      name: "my tile",
      img: "/data/img/terrain/mytile.png",
      properties: ["flat", ...],
      color: "#12ABCD"
    },

 * The property name (`MY_TILE`) is not important; it should be unique and useful for debugging.
 * The `symbol` declares how the tile is specified in map files; this must also be unique. When possible, use the [official Wesnoth terrain codes](http://wiki.wesnoth.org/TerrainCodeTableWML) so our map files can be fully Wesnoth-compatible.
 * The `name` property specifies a human-readable name for the terrain as it might be displayed to a player.
 * The `img` property refers to a client-usable path for the tile's image. The game currently uses [Battle for Wesnoth's excellent terrain images](https://github.com/wesnoth/wesnoth/tree/master/data/core/images/terrain) (look for terrain images with straightforward names like `grass.png`, rather than `grass-nw.png`, which are used for connecting terrain tiles together). By convention, the images should be placed in `/static/data/img/terrain`, but they could be loaded from anywhere.
 * The `properties` field is an array of strings specifying the tile's terrain properties. These should be selected from the terrain keys used by the unit types' `moveCost` and `cover` dictionaries (e.g. `flat`, `swamp`, `forest`, etc.). A tile will typically only have one terrain property, but some have several (e.g. a Ford tile is `flat` and `shallow water`). A space has the union of it base-tile's properties and overlay-tile's properties. When a unit passes through a space, it uses whichever property gives it the cheapest move cost and whichever property gives it the best defense.

Supposing we want to add a "Swampy Castle" base tile, our property listing in `Terrain.bases` should look like


    var Terrain = {
        bases: {
            ...
            SWAMP_CASTLE: {
                symbol: "Cs",
                name: "swampy castle",
                img: "/data/img/terrain/swampy_castle.png",
                properties: ["castle", "swamp"],
                color: "#12ACDF"
           },
      ...

You can add the tile to a map in `/static/data/maps` to test it out.

# Adding a new unit

1. Copy one the the JSON data files from `/static/data/units` to use as a base. For this tutorial, we'll assume you save this copy as `new_unit.json` (but you can name it anything you like).

2. Edit your `new_unit.json` file with the new unit's stats. When you're done, you may want to validate your JSON on http://jsonlint.com to make sure you haven't introduced syntax errors.

    ```
{
  "name": "Grunt",       // unit type name

  "img": "/data/img/units/grunt.png",  // image path

  "cost": 16,                 // gold cost to recruit

  "move": 4,                  // move points

  "alignment": "chaotic",     // chaotic, lawful, or neutral
                              // (determines day/night attack bonus)

  "maxHp": 25,                // base max HP for this type

  "maxXp": 30,                // base XP to level

  "level": 1,                 // unit level

  "advancesTo": ["warrior"],  // array of level-up options
                              // (this refers to the unit in `warrior.json`)

  "attributeCount": 2,            // number of attributes a new unit gets

  "attributePool": ["healthy"],   // array of extra attribute options beyond
                                  //   quick, strong, intelligent, resilient

  "fixedAttributes": ["undead"],  // attributes possessed by all units of this type

  "terrain": {
    "flat": { "move":1, "cover":0.5 },    // move cost and defense cover
    "swamp": { "move":2, "cover":0.2 },   // for each terrain type
    "forest": { "move":2, "cover":0.6 },
    ...
    "unwalkable":{ "move":-1, "cover":0 }, // move of -1 indicates impassable terrain
    "fungus":{ "move":3, "cover":0.5 },
    "impassable": { "move":-1, "cover":0 }
  },

  "attacks":[                     // array of attacks
    {
      "name":"Sword",             // human-readable name
      "type":"melee",             // melee or ranged
      "damageType":"blade",       // see resistance types, below
      "number":2,                 // number of swings
      "damage":9,                  // damage per swing
      "properties":["poison"]     // list of special properties
    }
  ],

  "resistances": {                // resistences to damage types
    "arcane": 0.2,                // 0.2 is a 20% reduction
    "blade": -0.4,                // -0.4 is a 40% *increase* in damage
    "cold":   0.0,
    "fire":   0.4,
    "impact": 0.0,
    "pierce": 0.0
  }
}
    ```

3. Add the name of your file, without the extension (so, here, `"new_unit"`) as a string to the `protoList` array in `/static/shared/unit.js`.

4. If you want you unit to be directly recruitable by a faction, add the name of your file (here, `"new_unit"`) to the `recruitList` array inside the faction's JSON data file in `/static/data/races`