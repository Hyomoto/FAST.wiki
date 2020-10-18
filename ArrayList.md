|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## ArrayList( size, *default )
*Implements:* [Array](https://github.com/Hyomoto/FASTv33/wiki/Array)

An array that has the same functionality as a list. The array size is managed internally, and when entries are added or removed, the array will grow to accomidate future values.  It does not deallocate when shrunk.  Thus you should alway use methods to interact with the array to ensure it is not destabilized.  You can change the `aggressiveness` to affect how much space is allocated when the array grows.
```GML

array = new ArrayList( 10, 0 );

array.insert( 5, 10 );
array.remove( 0 );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|size|`undef`|none provided|
|*default|`undef`|none provided|

## Methods
|Jump To|[`top`](#)|[**insert**](#insert-index-value-)|[**remove**](#remove-index-)|[**add**](#add-value-)|
|---|---|---|---|---|
> ### insert( index, value )
*Returns:* `value`
|Name|Type|Purpose|
|---|---|---|
|index|`int`|The index to insert the value at, must be <= the size of the array|
|value|`mixed`|The value to insert into the array|

no description provided
***
> ### remove( index )
*Returns:* N/A 'undefined`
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
