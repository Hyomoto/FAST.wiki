|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|-|
>## ValueNotFound( _call, _value, _index )
*Implements:* [__Error__](__Error__)

Returned when a search is made for a value that doesn't exist in a data structure.
## Arguments
|Name|Type|Purpose|
|---|---|---|
|_call|`undef`|No description|
|_value|`undef`|No description|
|_index|`undef`|No description|

## Methods
|Jump To|[`top`](#)|
|---|---|

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|message|`undef`| conc( "The value(", _value, ") provided to function \"", _call, "\" didn't exist in the structure." )|No description.|
|index|`undef`| _index|No description.|
