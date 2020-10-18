|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## ArrayString( array/size, default )
*Implements:* [Array](https://github.com/Hyomoto/FASTv33/wiki/Array)

An Array wrapper specifically for holding and sorting strings.
```GML

var _array = new ArrayString( "Hello", "Amanda", "Cars", "Banana" );

_array.sort( true );

show_debug_message( _array );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|array/size|`undef`|{mixed}	Either the starting array to use, or the size of the array to create.|
|default|`undef`|{mixed}	optional: if provided, will fill the newly created array. Default: `undefined`|

## Methods
|Jump To|[`top`](#)|[**sort**](#sort-ascending-)|
|---|---|---|
> ### sort( ascending )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|ascending|`bool`|If true, will sort from A-Z, otherwise Z-A|

Sorts the array in alphabetical order.
***

## Variables
|Jump To|[`top`](#)|
|---|---|

No variables defined.
