|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|-|
>## BadJSONFormat( _call )
*Implements:* [__Error__](__Error__)

Thrown when a JSON string is provided that can not be properly converted into an expected type.
## Arguments
|Name|Type|Purpose|
|---|---|---|
|_call|`undef`|No description|

## Methods
|Jump To|[`top`](#)|
|---|---|

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|message|`undef`| conc( "The function ", _call, " expected a JSON string, but it could not be converted." )|No description.|
