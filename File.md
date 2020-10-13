|Jump To|[`Go Back`](https://github.com/Hyomoto/FASTv33/wiki/File-Handling-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## File( *read_only )
*Implements:* [GenericOutput()](https://github.com/Hyomoto/FASTv33/wiki/GenericOutput)

generic File handling object
```GML
 var _file = new File();
 
 _file.write( "Hello World!" );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|`*read_only`|undef||
## Methods
|Jump To|[`top`](#)|[reset](#reset)|[size](#size)|[exists](#exists)|[read](#read)|[peek](#peek-index-)|[poke](#poke-index-value-)|[write](#write-value-)|[remaining](#remaining)|[eof](#eof)|
|---|---|---|---|---|---|---|---|---|---|---|
||[**save**](#save)|[**close**](#close)|[**discard**](#discard)|[**clear**](#clear)|[**is**](#is-type-)|[**toArray**](#toarray)|[**toString**](#tostring)|
> ### reset()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### size()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### exists()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### read()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### peek( index )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`index`|undef||

***
> ### poke( index, value )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`index`|undef||
|`value`|undef||

***
> ### write( value )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`value`|undef||

***
> ### remaining()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### eof()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### save()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### close()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### discard()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### clear()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### is( type )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|`type`|struct id|The structure type to compare this against.|

Returns `true` if the provided type is File.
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

* writable - No description provided.
* contents - No description provided.
* next - No description provided.
* saveIndex - No description provided.

