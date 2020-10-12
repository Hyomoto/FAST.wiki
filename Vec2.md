|Jump To|[`Go Back`](https://github.com/Hyomoto/FASTv33/wiki/Data-Types-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## Vec2( x, y )
A simple, garbage-collected two-dimensional vector.
```GML
var _vec2 = new Vec2( 32, 20 );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|x|real|The x position in this vector|
|y|real|The y position in this vector|

## Methods
|Jump To|[`top`](#)|[set](#set-x-y-)|[add](#add-vec2-)|[subtract](#subtract-vec2-)|[multiply](#multiply-vec2-)|[divide](#divide-vec2-)|[dot](#dot-vec2-)|[toArray](#toArray)|[toString](#toString)|[is](#is)|
|---|---|---|---|---|---|---|---|---|---|---|
>### set( x, y )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|x|real|The x position in this vector|
|y|real|The y position in this vector|

Used to set both the x and y coordinates in this vector with a single method.
***
>### add( Vec2 )
*Returns:* Vec2
|Name|Type|Purpose|
|---|---|---|
|Vec2|Vec2|The Vec2 to add to this one|

Used to add two Vec2's together
***
>### subtract( Vec2 )
*Returns:* Vec2
|Name|Type|Purpose|
|---|---|---|
|Vec2|Vec2|The Vec2 to subtract from this one|

Subtracts the provided Vec2 from this one.
***
>### multiply( Vec2 )
*Returns:* Vec2
|Name|Type|Purpose|
|---|---|---|
|Vec2|Vec2|The Vec2 to multiple this one by|

Multiplies this Vec2 by the provided one.
***
>### divide( Vec2 )
*Returns:* Vec2
|Name|Type|Purpose|
|---|---|---|
|Vec2|Vec2|The Vec2 to multiple this one by|

Divides this Vec2 by the provided one.
***
* dot( Vec2 )
>### divide( Vec2 )
*Returns:* Real
|Name|Type|Purpose|
|---|---|---|
|Vec2|Vec2|The Vec2 to find the dot product of|

Finds the dot product of this vector and the provided one.
***
>### toArray()
*Returns:* array (`[x,y]`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns this Vec2 as an array.
***
>### toString()
*Returns:* string (`"x, y"`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns this Vec2 as a comma-separated string.
***
|Jump To|[`top`](#)|
|---|---|
## Variables
* x - the x position of this vector
* y - the y position of this vector