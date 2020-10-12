|Jump To|[`Go Back`](https://github.com/Hyomoto/FASTv33/wiki/Data-Types-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## Pair( a, b )
A simple garbage-collected pair of values.
```GML
var _pair = new Pair( "Hello", "World!" )

show_debug_message( _pair.a + _pair.b );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|a|mixed|The value of a|
|b|mixed|The value of b|

## Methods
|Jump To|[`top`](#Top)|[equals](#equals-a-b-)|
|---|---|---|
>### equals( a, b )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|a|mixed|The value to compare a to|
|b|mixed|The value to compare b to|

This method is used to compare two values against this pair to see if they match. This is a strict comparison, thus it will only return true if both a and b match the provided arguments.
***
>### equals( Pair )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|Pair|Pair|A Pair to compare this one to|

This method can also be provided another Vec2 for purposes of comparison. This is a strict comparison of the internal values, testing a Pair against itself will return true, but does not test if the Vec2 structures are the same one.
***
## Variables
|Jump To|[`top`](#Top)|
|---|---|
* a - description
* b - description