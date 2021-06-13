|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|-|
>## IndexOutOfBounds( _call, _index, _bounds )
*Implements:* [__Error__](__Error__)

Thrown when a call is made to index a data structure that is out of bounds
## Arguments
|Name|Type|Purpose|
|---|---|---|
|_call|`undef`|No description|
|_index|`undef`|No description|
|_bounds|`undef`|No description|

## Methods
|Jump To|[`top`](#)|
|---|---|

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|message|`undef`| conc( "The provided index(", _index, ") to function \"", _call, "\" was out of range(size was ", _bounds, ")." )|No description.|
