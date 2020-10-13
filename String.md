|Jump To|[`Go Back`](https://github.com/Hyomoto/FASTv33/wiki/Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## String( string )
Provides a wrapper for the basic string data type, as well as an interface for implementing extended String types.
```GML
var _string = new String( "Hello World!" );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|`string`|string|Sets the initial contents of this String|
## Methods
|Jump To|[`top`](#)|[size](#size)|[set](#set-string-)|[draw](#draw-x-y-font-color-)|[draw_ext](#draw_ext-x-y-font-color-halign-valign-)|[width](#width-font-)|[height](#height-font-)|[is](#is-type-)|[toArray](#toarray)|[toString](#tostring)|
|---|---|---|---|---|---|---|---|---|---|---|
> ### size()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

returns the number of characters in the String
***
> ### set( string )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`string`|string|Sets the contents of this String|

***
> ### draw( x, y, font, color )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`x`|undef||
|`y`|undef||
|`font`|undef||
|`color`|undef||

***
> ### draw_ext( x, y, font, color, halign, valign )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`x`|undef||
|`y`|undef||
|`font`|undef||
|`color`|undef||
|`halign`|undef||
|`valign`|undef||

***
> ### width( font )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`font`|undef||

***
> ### height( font )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`font`|undef||

***
> ### is( type )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|`type`|struct id|The structure type to compare this against.|

Returns `true` if the provided type is String.
***
> ### toArray()
*Returns:* array (`[values...]`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the structure as a array.
***
> ### toString()
*Returns:* string (`"string"`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the structure as a string.
***
## Variables
|Jump To|[`top`](#)|
|---|---|

* content - No description provided.

