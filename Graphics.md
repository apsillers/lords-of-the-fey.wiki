Drawing is handled by [EaselJS](http://www.easeljs.com). To get started learning their API, look at the demos on their homepage, and see [the API reference](http://www.createjs.com/Docs/EaselJS/modules/EaselJS.html). The fundamental components of EaselJS are:

* [`Stage`](http://www.createjs.com/Docs/EaselJS/classes/Stage.html) - this is the EaselJS representation of the start of the canvas
* [`Shape`](http://www.createjs.com/Docs/EaselJS/classes/Shape.html) - a Shape has an `x`, `y`, `rotation`, and a `graphics` representation
* [`Graphics`](http://www.createjs.com/Docs/EaselJS/classes/Graphics.html) - a Graphics object is where the real drawing takes place, with functions like `drawRect`, `drawCircle`, and `lineTo`
* [`Container`](http://www.createjs.com/Docs/EaselJS/classes/Container.html) - holds multiple Shapes; useful for moving groups of relatively-positioned shapes together
* [`Bitmap`](http://www.createjs.com/Docs/EaselJS/classes/Bitmap.html) - an image to display on the canvas

In this project's code, most shapes are given an `owner` property, which refers to the game space that the shape is positioned over. This is useful, for example, in click listeners: when a shape's is clicked, that shape object can refer to is `owner` property to find out its position on the game board.

    someUnitShape.addEventListener("click", function(e) {
        var theShape = e.target;
        var owningSpace = theShape.owner;
        console.log("this unit is at ", owningSpace.x, owningSpace.y);
    });

By default, a shape only knows its pixel-based `x` and `y` position on the canvas. By consulting `owner.x` and `owner.y`, the shape knows its x/y position on the game hex grid.

The `world` object (in `grid.js`) handles adding spaces and units to the canvas, and the `ui` object (in `ui.js`) handles moving them around.