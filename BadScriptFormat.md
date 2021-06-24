|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|-|
>## BadScriptFormat( _type, _source, _line_number, _line )
*Implements:* [__Error__](__Error__)

Returned when a search is made for a value that doesn't exist in a data structure.
## Arguments
|Name|Type|Purpose|
|---|---|---|
|_type|`undef`|No description|
|_source|`undef`|No description|
|_line_number|`undef`|No description|
|_line|`undef`|No description|

## Methods
|Jump To|[`top`](#)|
|---|---|

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|message|`undef`| conc( _type, " at line ", _line_number, " in " + _source + "!\n>> " + _line)|No description.|
