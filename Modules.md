FAST is a lightweight tool-oriented library designed to augment GameMaker's built-in feature set by simplifying common uses and filling in some notable omissions.  It is designed to work with GML, not replace it, and integrates itself with common GM constants, events and features wherever possible.  It only does as much as you need, and what you need to do it will make simpler.

FAST consists of nine modules:
* [Core](#core)
* [Database](#database)
* [File Handling](#file-handling)
* [Input Handling](#input-handling)
* [Logging](#logging)
* [Pointer](#pointer)
* [Publisher](#publisher)
* [Render](#render)
* [Scripting](#scripting)

Scroll down to read more about each feature.

### [Core](https://github.com/Hyomoto/FASTv33/wiki/Core-(3.3))
The basic component of FAST is Core. It provides a simple event framework, functions designed to fill in notable omissions (such as string_explode), a text parser and string formatter, an a slew of wrappers for native data structures, and garbage-collected data structure replacements.  All other modules rely on Core, and thus it is required to use FAST.

### [Database](https://github.com/Hyomoto/FASTv33/wiki/Database-(3.3))
Working with external files to get data into GameMaker can be cumbersome and require a lot of code.  Database provides a JSON-like language for writing external files with the addition of many convenience features.  This includes static values, inheritance and templating, as well as the ability to specify custom data types easily, thus expanding it to meet your own needs.  Additionally, the data is loaded into a DsTree which allows seeking the data via string paths, ie: `database.get( "enemies.goblin.health" )`.  Database is written with large data sets in mind, such as RPGs, but it can also be effective for localization systems as strings can be looked up via keys.

### [File Handling](https://github.com/Hyomoto/FASTv33/wiki/File-Handling-(3.3))
GameMaker attempts to make file handling simple, but files have to remain "open" while in use, only write when they are closed again and re-reading a file would require closing and re-opening it.  The File Handling module provides a framework for converting external files into internal structures that can be written to and read from on demand, as well as wrappers for common file types such as binary, text and ini.  For example, to create a new text file you can write, `var _file = new FileText( "text.txt", false, true )` and then you can write to it with `_file.write( "Hello!" )`

### [Input Handling](https://github.com/Hyomoto/FASTv33/wiki/Input-Handling-(3.3))
One of the most common problems a developer faces is how to consolidate inputs from different sources, ie: touchscreens, the mouse, keyboard and gamepads, into a simple interface.  The second problem they often face is how to make rebinding simple.  FAST Input Handling seeks to solve both of these problems together by providing an easy-to-define, easy-to-bind and easy-to-use InputDevice.  Take this simple controller interface:
```GML
var _input = new InputDevice( "jump", "shoot" );

_input.jump.bind( new KeyboardKey( vk_space ) );
_input.shoot.bind( new KeyboardKey( "Z" ), new MouseButton( mb_left ) );
```
We can now easily get inputs from our device:
```GML
if ( _input.jump.pressed() ) {}
```
You are free to rebind any input at any time.  FAST also provides easy gamepad support that handles connections, disconnections and assignment.
```GML
var _gamepad = new GamepadXbox();
```
We're done.  Our gamepad is literally ready to be used immediately with no fuss, and no muss.  We can then use this gamepad with our InputDevice:
```GML
_input.jump.bind( new KeyboardKey( vk_space ), _gamepad.a );
```
Input sources inherit from a generic interface, meaning its also exceptionally simple to write new input sources.  Whether you want your inputs to come from a keyboard, a touchscreen or even the clipboard, it doesn't matter.  FAST Input Handling makes it easy to build.

### [Logging](https://github.com/Hyomoto/FASTv33/wiki/Logging-(3.3))
Using File Handling, it's already pretty easy to write a simple logging system, that's why FAST Logging uses it.  However, Logging goes one step further.  It makes it easy to bind where the outputs go to, thus you could write to a file, a network interface, the output console, or everywhere you deem necessary.  It comes with a basic error level framework allowing you to choose what level of logging you wish to see out-of-the-box, as well as write your own loggers.  Most systems in FAST rely on FAST Logging to provide their error outputs, thus preventing them from clogging up game-specific logging.

### Pointer
Pointer is still under development.  It's purpose is to do for pointer interfaces what Input Handling does from controller interfaces, make them easy to write and powerful to work with.

### Publisher
FAST Publisher is a simple pub/sub framework for message distribution that can be used for your own purposes, but also provides an out-of-the-box global channel framework if you want it.

### Render
Resolution scaling is one of the most annoying things to get right in GMS.  Supporting multiple resolutions, especially with pixel perfect games, can be tedious and annoying.  FAST Render provides a simple interface to work with and tries to provide just the right results.  The render itself is also easily extensible, allowing you to inject your own features into FAST's pipeline if needed.

## [Scripting](https://github.com/Hyomoto/FASTv33/wiki/Scripting-(3.3))
There are many external scripting solutions, but many of them suffer from a portability issue: sure, they work on Windows, but will they work on other platforms?  FAST Scripting is entirely GML-based and thus portable to whatever systems GMS is.  It uses a Lua-like syntax, but also incorporates some basic Yarn-like features to make it broadly accessible for many tasks.
