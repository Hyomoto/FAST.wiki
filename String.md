|Jump To|[`Go Back`](https://github.com/Hyomoto/FASTv33/wiki/Data-Types-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## String( string )
String is a wrapper for the basic string data type, as well as an interface for implementing extended String types.
```GML
var _string = new String( "Hello World!" )
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|string|string|Sets the initial contents of this String|

## Methods
|Jump To|[`top`](#Top)|[set](#set-value-)|[size](#size)|[width](#width-font-)|[height](#height-font-)|[draw](#draw-x-y-font-color-)|[draw_ext](#drawext-x-y-font-color-halign-valign-)|[toArray](#toarray)|[toString](#toString)|[is](#is)|
|---|---|---|---|---|---|---|---|---|---|---|
>### set( value )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|value|mixed|Sets the string to this value|

Sets the content of this string to the given value. If the provided value is not a string, GMS will attempt to convert it. This method protects the structure by ensuring the provided value is formatted properly.
***
>### size()
*Returns:* integer (`0..`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the length of the string in characters.
***
>### width( font )
*Returns:* integer (`0..`)
|Name|Type|Purpose|
|---|---|---|
|font|integer|Optional: the id of a font asset|

Returns the width, in pixels, of the string in the given font. If this argument is omitted, the current font will be used.
***
>### height( font )
*Returns:* integer (`0..`)
|Name|Type|Purpose|
|---|---|---|
|font|integer|Optional: the id of a font asset|

Returns the height, in pixels, of the string in the given font. If this argument is omitted, the current font will be used.
***
>### draw( x, y, font, color )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|x|integer|the x position to draw the text at|
|y|integer|the y position to draw the text at|
|font|integer|Optional: the id of a font asset|
|color|integer|Optional: the color to draw the text in|

Draws the string at the given location and, if provided, the font and color. If `undefined` is provided for either of these arguments, or they are not provided at all, the current font and/or color will be used.
***
>### draw( x, y, font, color, halign, valign )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|x|integer|the x position to draw the text at|
|y|integer|the y position to draw the text at|
|font|integer|the id of a font asset|
|color|integer|the color to draw the text in|
|alignh|constant|Horizontal alignment: `fa_left`,`fa_center` or `fa_right`|
|alignv|constant|Vertical alignment: `fa_top`,`fa_middle` or `fa_bottom`|

Draws the string at the given location and alignment in the chosen the font and color. If `undefined` is provided for either of those arguments the current font and/or color will be used.
***
>### toArray()
*Returns:* array (`["a"..]`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns this string as an array of characters.
***
>### toString()
*Returns:* string (`"string"`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the string.
***
>### is( type )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|type|struct id|The structure type to compare this against|

Returns `true` if the provided type is String.
***
## Variables
|Jump To|[`top`](#Top)|
|---|---|
* content - the internal string


### Surface( w, h )
The Surface wrapper provides an expanded interface for dealing with surfaces. They can be set to redraw periodically, or only on request.  A surface will always redraw if it is flushed from VRAM.
```GML
if ( surface.update() ) {
  surface.set();
    draw_text( 10, 10, "Hello World!" );
  surface.reset();
}
surface.draw( 0, 0 );
```
* create() - Recreates the surface.
* free() - Frees the surface.
* set() - Sets the surface as the current draw target.
* reset() - Pops the surface if it is the current draw target.
* draw( x, y ) - Draws the surface at x, y.
* update( force ) - Returns true if the surface should be redrawn, and will recreate the surface if it doesn't exist.
### Timer( \*format, \*decimal_places )
The Timer provides the difference between two times in your program. It can be used to get the raw time or, if drawn, as a formatted string. If format and decimal_places are defined, they will override the default "$S" and 1 respectively.
```GML
var _timer = new Timer();

show_debug_message( _timer );
```
* reset() - Resets the timer.
* elapsed() - Returns how much time has elapsed since the timer was last reset().
* toString() - Returns a StringTime formatted string with the time elapsed.
