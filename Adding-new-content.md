# Adding a new terrain tile

A terrain tile has four primary components:

 * a name
 * an image that visually represents the tile on the map
 * a short identifier used to refer to the tile type in map files
 * a list of terrain properties strings

A terrain tile can either be a *base* tile or an *overlay* tile. Every space must have a base, but may or may not have an overlay. In map files, spaces are expressed as a stand-alone identifier (like `Bs`, for base-only spaces) or two identifiers joined by a caret (like `Bs^Ov`, for base-plus-overlay spaces).

To add a new tile type, simply add a new property to either `Terrain.bases` or `Terrain.overlay` in `/static/shared/terrain.js`. The property listing should be formatted like

    MY_TILE: {
      symbol: "Mt",
      name: "my tile",
      img: "/data/img/terrain/mytile.png",
      properties: ["flat", ...]
    },

 * The property name (`MY_TILE`) is not important; it should be unique and useful for debugging.
 * The `symbol` declares how the tile is specified in map files; this must also be unique. When possible, use the [official Wesnoth terrain codes](http://wiki.wesnoth.org/TerrainCodeTableWML) so our map files can be fully Wesnoth-compatible.
 * The `name` property specifies a human-readable name for the terrain as it might be displayed to a player.
 * The `img` property refers to a client-usable path for the tile's image.
 * The `properties` field is an array of strings specifying the tile's terrain properties. These should be selected from the terrain keys used by the unit types' `moveCost` and `cover` dictionaries (e.g. `flat`, `swamp`, `forest`, etc.). A tile will typically only have one terrain property, but some have several (e.g. a Ford tile is `flat` and `shallow water`). A space has the union of it base-tile's properties and overlay-tile's properties. When a unit passes through a space, it uses whichever property gives it the cheapest move cost and whichever property gives it the best defense.

Supposing we want to add a "Swampy Castle" base tile, our property listing in `Terrain.bases` should look like

    var Terrain = {
        bases: {
            ...
            SWAMP_CASTLE: {
                symbol: "Cs",
                name: "swampy castle",
                img: "/data/img/terrain/swampy_castle.png",
                properties: ["castle", "swamp"]
           },
      ...

# Adding a new unit

Soon!