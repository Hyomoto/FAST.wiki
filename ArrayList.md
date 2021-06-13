|Jump To|[`Go Back`](undefined)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|
>## ArrayList(  )
*Implements:* [__IterableList__](__IterableList__)

A wrapper for the built-in GML array data structure.

## Methods
|Jump To|[`top`](#)|[**index**](#index-index-)|[**next**](#next-)|[**previous**](#previous-)|[**push**](#push-values...-)|[**insert**](#insert-index-value-)|[**replace**](#replace-index-value-)|[**pop**](#pop-index-)|[**clear**](#clear-)|[**size**](#size-)|[**from_array**](#from_array-_a-)|
|---|---|-|-|-|-|-|-|-|-|-|-|
> ### index( index )
*Returns:* `mixed`

*Throws:* [IndexOutOfBounds](IndexOutOfBounds)
|Name|Type|Purpose|
|---|---|---|
|index|`int`|The position to read from|

Reads the value at the given index in the list.  If the index is out of range an IndexOutOfBounds will be thrown.
***
> ### next(  )
*Returns:* `mixed` or [EOL](EOL)
|Name|Type|Purpose|
|---|---|---|
|None|||

No description.
***
> ### previous(  )
*Returns:* `mixed` or [EOL](EOL)
|Name|Type|Purpose|
|---|---|---|
|None|||

No description.
***
> ### push( *values... )
*Returns:* `self`
|Name|Type|Purpose|
|---|---|---|
|*values...|`mixed`|One or more values|

Adds the given values to the end of the list
***
> ### insert( index, value )
*Throws:* [IndexOutOfBounds](IndexOutOfBounds)
|Name|Type|Purpose|
|---|---|---|
|index|`int`|The position to insert at|
|value|`mixed`|The value to be inserted|

Inserts the value at the given index in the list.  If the index is out of range an IndexOutOfBounds will be thrown.
***
> ### replace( index, value )
*Throws:* [IndexOutOfBounds](IndexOutOfBounds)
|Name|Type|Purpose|
|---|---|---|
|index|`int`|The position to write to|
|value|[Mixed](mixed)|The value to write|

Writes the value to the given index in the list.  If the index is out of range an IndexOutOfBounds will be thrown.
***
> ### pop( *index )
*Returns:* `mixed`

*Throws:* [IndexOutOfBounds](IndexOutOfBounds)
|Name|Type|Purpose|
|---|---|---|
|*index|`int`|If provided, the value will be 'popped' from this position|

Removes an entry from the list and returns its value.  If an index is provided it will remove and return that item, otherwise it will look for the last entry in the list. If the index is out of range, or the list is empty, an IndexOutOfBounds will be thrown.
***
> ### clear(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Clears the list
***
> ### size(  )
*Returns:* `int`
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the size of the list
***
> ### from_array( _a )
|Name|Type|Purpose|
|---|---|---|
|_a|undef|No description|

No description.
***

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|__Content|`undef`| []|No description.|
|__Index|`undef`| 0|No description.|
