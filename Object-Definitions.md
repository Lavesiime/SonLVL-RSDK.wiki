> [!NOTE]
> This is developer documentation! If you only intend on editing existing objects, you can ignore this page entirely.

(just like every other page, this one's also a big WIP!-)

**Object definitions** are files that tell SonLVL-RSDK how to display objects. They control not only how the object appears, but the various properties that appear in the properties window when selecting an object, as well.

Object definitions are contained within the `SonLVLObjDefs` folder, contained either next to the [project file](../Project-Files), or next to a mod's `mod.ini`. Inside the `SonLVLObjDefs` folder, (ini files, talk more about this)

(Figure out how to format this, whether we wanna talk about tags first or the sprites and properties themselves, as well as how to properly talk about listing objects in the first place)

There are three different levels of object definitions - basic ini defs, XML defs for higher-level stuff, and then C# defs for complex objects. Before getting into the nitty-gritty of it, there are a few general tags that are worth noting first:

There are three different types of object definitions, each suited for different complexities:
- Basic ini object definitions, for objects that only need to display a single sprite and have no additional properties.
- XML object definitions, for higher-level objects that may display several sprites or contain additional object properties.
- C# object definitions for complex objects that may require 

Before getting into the nitty-gritty of it, there are a few general tags that are worth noting first:

## Hidden

The `hidden` tag is used to mark objects that should not appear in the editor’s normal object lists. This tag is typically used for objects that should not be placed into scenes. For example, in Sonic 2, there is no purpose to placing a `Motobug Exhaust` object into the scene, so that object type is hidden by default. This hides it from both the Object Palette as well as the Add Object form, though it can still be spawned in a scene manually through changing an object’s type. 

In order to mark an object as Hidden:
- In an ini def, add `hidden=true`
- In an XML def, add `Hidden=“true”`
- In a C# def, add `public override bool Hidden { get { return true; } }`

## Debug

The debug tag is used to mark objects as debug objects. The sole purpose of this tag is to hide objects when exporting maps with the `Hide Debug Objects` setting checked. For example, Invisible Block objects normally don’t appear in-game and can only be seen when in Debug Mode, so they are marked with the debug tag.

In order to mark an object as Debug:
- In an ini def, add `debug=true`
- In an XML def, add `Debug=“true”`
- In a C# def, add `public override bool Debug { get { return true; } }`

# Basic INI Object Definitions

_Basic INI Object Definitions_ are best suited for objects that only display one sprite and have nothing else to them at all.

First off, you need to assign a sprite to the object. You can either specify a spritesheet and a SpriteFrame (akin to normal game scripts), or you can specify a `.ani` file to load instead. For a spritesheet, the format is as follows:

```ini
sheet=[path to spritesheet gif]
frame=[SpriteFrame numbers)
```

For example, if a Ring's script is as follows:
```php
LoadSpriteSheet("Global/Items.gif")
SpriteFrame(-8, -8, 16, 16, 1, 1)
```

Then the object definition frame data for it would look like:
```
sheet=Global/Items.gif
frame=-8, -8, 16, 16, 1, 1
```

Alternatively, you can also load a sprite from an animation file, instead. The format for doing so is simply:
```ini
anim=[animation file]:[animation number]:[frame number]
```

For example, `anim=Sonic.ani:10:2` would load the 3rd frame (or ID: 2) from the 11th animation (or ID: 10) in `Data/Animations/Sonic.ani`.

Additionally, there

```ini
[Script/Path.txt]
; additional optional tags, see above
; if not included, will default to false
hidden=false
debug=false
```

# XML Object Definitions



# C# Object Definitions

In cases where XML does not satisfy an object's needs, C# code can instead be used to create object definitions.
