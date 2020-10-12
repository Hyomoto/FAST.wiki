### String( string )
The String wrapper provides an expanded interface to interact with strings such as formatting.
```GML
myString = new String( "Hello World!" );
```
#### Methods
* size() - returns the length of the string in characters.
* set( a ) - sets the string to a as returned from formatter().
* draw( x, y, font, color ) - draws the string at x, y with the given font and color.
* draw_ext( x, y, font, color, halign, valign ) - draws the string at x, y with the given font, color and alignments.
* width( a ) - returns the width of the string in font a.
* height( a ) - returns the height of the string in font a.
* toArray() - returns the string as a character array.
* toString() - returns the string.
#### Variables
* content -  the contained string
### StringNumber( string, format )
*Implements [Core:Array](#string-string-)*

Currently under revision.
### StringTime( seconds, decimals, format )
Given a time, in seconds, will output a formatted time string.
* seconds - the number of seconds in this time
* decimals - the number of decimals to use
* format - the display format, $H, $M and $S will be replaced with hours, minutes, and seconds.
```GML
var _time = new StringTime( get_timer(), 0, "$H hours, $M minutes, and $seconds" );

show_debug_message( _time );
```
*Implements [Core:Array](#string-string-)*
#### Methods
* set( a ) - will convert a seconds into a formatted time string
#### Variables
* format - the format as provided by the format argument
* decimals - the decimals as provided by the decimals argument
### Pair( a, b )
A simple garbage-collected, two-value structure. Sets the initial values to a and b.
```GML
myPair = ( "Hello", "World!" );
```
* equals( a, b ) - Returns if the structure a, b values match a, b.
* equals( Pair ) - Returns if the provided Pair matches this one.
* a - the a value.
* b - the b value.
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
### Vec2( x, y )
A garbage-collected, two-dimensional vector structure.
```GML
myVec = new Vec2( 2, 5 );
```
* set( x, y ) - Sets the x and y values of this vector.
* add( Vec2 ) - Adds Vec2 to this one.
* subtract( Vec2 ) - Subtracts Vec2 from this one.
* Multiply( Vec2 ) - Multplies this vectory by Vec2.
* Divide( Vec2 ) - Divides this vector by Vec2.
* dot( Vec2 ) - Returns the dot product of this vector and Vec2.
* toArray() - Returns this vector as an array.
* toString() - Returns this vector as an array as a string.