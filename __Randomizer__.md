|Jump To|[`Go Back`](undefined)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|
>## __Randomizer__(  )
*Implements:* [__Struct__](__Struct__)

A template for creating psuedorandom number generators.  By itself it produces no output, as it must be extended to produce a result.

## Methods
|Jump To|[`top`](#)|[**next**](#next-)|[**seed**](#seed-seed-)|[**next_int**](#next_int-end-)|[**next_range**](#next_range-start-end-)|
|---|---|-|-|-|-|
> ### next(  )
*Returns:* `int`
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the next random integer from the generator.
***
> ### seed( seed )
*Returns:* `self`
|Name|Type|Purpose|
|---|---|---|
|seed|`int`|The seed to set the number generator to.|

Sets the starting seed for the randomizer.
***
> ### next_int( end )
*Returns:* `int`
|Name|Type|Purpose|
|---|---|---|
|end|`int`|The end number|

Returns a number between 0 and end inclusive.
***
> ### next_range( start, end )
*Returns:* `int`
|Name|Type|Purpose|
|---|---|---|
|start|`int`|The start number|
|end|`int`|The end number|

Returns a number between start and end inclusive.
***

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|__State|``int``| 0|The internal state of the randomizer|
