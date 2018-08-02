Levels in the game are created in [Tiled] and then converted to a JSON level file, which has a format specific to the game. 

## Creating a Level

Levels are made by first creating them in [Tiled] and then converting the map file into a JSON level file using the `TiledToJson.rb` ruby script or `TiledToJson.exe` executable. 

Make sure you have [Tiled] installed. Open it up and click `New Map...`. Make sure Orientation is Orthogonal, the Tiled layer format is CSV, the Tile render order is Left Up, and the Tile size is 64x64px. The map size does not matter, but 20x20 is a fine size. 

![tiled tutorial image 1](TODO "tiled tutorial image 1")

Only [Object Layers](http://doc.mapeditor.org/en/stable/manual/layers/#object-layers) are used by the conversion file, so feel free to remove the default Tile layer. The number of object layers does not matter, so feel free to use as many of them as you want to organize the level.

![tiled tutorial image 2](TODO "tiled tutorial image 2")

All objects should be Rectangles when you're adding them to the level. All objects, except for Ground, must be a specific size (usually a 1x1 unit block).

![tiled tutorial image 3](TODO "tiled tutorial image 3")

The `Type` property in Tiled will determine what kind of object it is turned into in the conversion script. If the type property is not set correctly, it will not show up in the converted JSON level file. Some objects also need the `Name` property or [custom properties](http://doc.mapeditor.org/en/stable/manual/custom-properties/) to be set for special behavior. The table on the bottom of this page will say what properties need to be set for each type of object. 

This screenshot shows an example of the properties for a single-linked list platform.

![tiled tutorial image 4](TODO "tiled tutorial image 4")

Once you have created the level file, you can build the JSON level file from it.

## Building a JSON Level File from a Tiled File

When you have a Tiled level file created, you may then convert/built it into a JSON level file using the `TiledToJson.rb` ruby script or `TiledToJson.exe` executable.

First, place the file into a directory with the TiledToJson.rb script or executable. 

![tiled tutorial building 1]

## Adding Instruction Panels



## Level Editor References Guide

This table tells you what the Type filed of an object in Tiled should be for it to be converted to the proper game object for the script.




[Tiled]: https://www.mapeditor.org/