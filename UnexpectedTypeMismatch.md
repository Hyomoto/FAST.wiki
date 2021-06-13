|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|-|
>## UnexpectedTypeMismatch( _call, _value, _expected )
*Implements:* [__Error__](__Error__)

Thrown when a value is returned legally, but is not of the type expected.
## Arguments
|Name|Type|Purpose|
|---|---|---|
|_call|`undef`|No description|
|_value|`undef`|No description|
|_expected|`undef`|No description|

## Methods
|Jump To|[`top`](#)|
|---|---|

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|message|`undef`| conc( "The function ", _call, " expected type of ", _expected, " but recieved ", typeof( _value ), "." )|No description.|
