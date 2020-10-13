|Jump To|[`Go Back`](https://github.com/Hyomoto/FASTv33/wiki/Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## Array( array/size, default )
A wrapper for primitive arrays and an interface for building more complex ones.
```GML
 array = new Array( 10, 0 );
 
 array = new Array( [ 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ] );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|`array/size`|undef||
|`default`|undef||
## Methods
|Jump To|[`top`](#)|[sort](#sort)|[size](#size)|[swap](#swap-a-b-)|[unique](#unique)|[concat](#concat-target-)|[difference](#difference-target-)|[union](#union-target-)|[contains](#contains-value-)|[set](#set-index-value-)|
|---|---|---|---|---|---|---|---|---|---|---|
||[**get**](#get-index-)|[**resize**](#resize-size-default-)|[**toArray**](#toarray)|[**toString**](#tostring-divider-)|[**is**](#is-type-)|
> ### sort()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Used as a template interface for constructors that inherit Array
***
> ### size()
*Returns:* int (`..0..`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the number of indexes in the array.
***
> ### swap( a, b )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`a`|int|The first position|
|`b`|int|The second position|

Swaps the position of two values in the array.
***
> ### unique()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns an array containing all of the unique elements in the array.
***
> ### concat( target )
*Returns:* array (`[values...]`)
|Name|Type|Purpose|
|---|---|---|
|`target`|array|The array to combine|

Returns an array containing all the elements from both arrays..
***
> ### difference( target )
*Returns:* array (`[values...]`)
|Name|Type|Purpose|
|---|---|---|
|`target`|array|The array to subtract|

Returns an array containing every element not in the provided array.
***
> ### union( target )
*Returns:* array (`[values...]`)
|Name|Type|Purpose|
|---|---|---|
|`target`|array|The array to union with|

Returns an array containing all of the unique elements between both arrays.
***
> ### contains( value )
*Returns:* int (`0..`)
|Name|Type|Purpose|
|---|---|---|
|`value`|mixed|The value to search for|

Return the first index which contains `value`, or -1 if it wasn't found.
***
> ### set( index, value )
*Returns:* `value`
|Name|Type|Purpose|
|---|---|---|
|`index`|int|The index to set|
|`value`|mixed|The value to assign|

Used to set an element in the array.
***
> ### get( index )
*Returns:* Mixed
|Name|Type|Purpose|
|---|---|---|
|`index`|int|The index to retrieve|

Used to get an element from the array.
***
> ### resize( size, default )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`size`|int|The new size for the array|
|`default`|mixed|optional: the value the array any new elements will be populated with. Default is `undefined`|

***
> ### toArray()
*Returns:* array (`[values...]`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the structure as a array.
***
> ### toString( divider )
*Returns:* string (`"string"`)
|Name|Type|Purpose|
|---|---|---|
|`divider`|string|optional: The divider between each element. Default: ", "|

Returns a comma-separated string(by default) of all values in the array.
***
> ### is( type )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|`type`|struct id|The structure type to compare this against.|

Returns `true` if the provided type is Array.
***
## Variables
|Jump To|[`top`](#)|
|---|---|

* content - the internal array

