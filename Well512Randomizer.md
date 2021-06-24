|Jump To|[`Go Back`](undefined)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|
>## Well512Randomizer(  )
*Implements:* [__Randomizer__](__Randomizer__)

A GML implementation of the Well512 randomizer as described by Chris Lomont in http://lomont.org/papers/2008/Lomont_PRNG_2008.pdf.  This is the same one used internally by GMS to produce random numbers,

## Methods
|Jump To|[`top`](#)|[**seed**](#seed-_seed-)|[**next**](#next-)|
|---|---|-|-|
> ### seed( _seed )
|Name|Type|Purpose|
|---|---|---|
|_seed|undef|No description|

No description.
***
> ### next(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

No description.
***

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|__State|`undef`| array_create( 16, 0 )|No description.|
|__Index|`undef`| 0|No description.|
