|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## ArrayList( array/size, default )
*Implements:* [Array](https://github.com/Hyomoto/FASTv33/wiki/Array)

An array that has the same functionality as a list. The array size is managed internally, and when entries are added or removed, the array will grow to accomidate future values.  It does not deallocate when shrunk.  Thus you should alway use methods to interact with the array to ensure it is not destabilized.  You can change the `aggressiveness` to affect how much space is allocated when the array grows.
```GML

var _array = new ArrayList( 10, 0 );

_array.insert( 5, 10 );
_array.remove( 0 );

show_debug_message( _array );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|array/size|`undef`|{mixed}	Either the starting array to use, or the size of the array to create.|
|default|`undef`|{mixed}	optional: if provided, will fill the newly created array. Default: `undefined`|

## Methods
|Jump To|[`top`](#)|[**insert**](#insert-index-value-)|[**remove**](#remove-index-)|[**add**](#add-value-)|
|---|---|---|---|---|
> ### insert( index, value )
*Returns:* `value`
|Name|Type|Purpose|
|---|---|---|
|index|`int`|The index to insert the value at, must be <= the size of the array|
|value|`mixed`|The value to insert into the array|


***
> ### remove( index )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|index|`int`|The index to remove|

Removes an index from the array, shrinking it.
***
> ### add( value )
*Returns:* `value`
|Name|Type|Purpose|
|---|---|---|
|value|`mixed`|The value to add to the array|

Adds a value to the end of the array, growing it if necessarry.
***

## Variables
|Jump To|[`top`](#)|
|---|---|
* aggression - A multiplier for many extra elements will be allocated when the array resizes. Default: 1.33
