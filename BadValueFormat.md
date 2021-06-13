|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|-|
>## BadValueFormat( _call, _type, _extra )
*Implements:* [__Error__](__Error__)

Thrown when a value could not be converted into an expected type.
## Arguments
|Name|Type|Purpose|
|---|---|---|
|_call|`undef`|No description|
|_type|`undef`|No description|
|_extra|`undef`|No description|

## Methods
|Jump To|[`top`](#)|
|---|---|

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|message|`undef`| conc( "The function ", _call, " failed to perform the expected type conversion to ", _type ,". ", _extra )|No description.|
