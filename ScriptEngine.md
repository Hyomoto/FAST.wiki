|Jump To|[`Go Back`](https://github.com/Hyomoto/FASTv33/wiki/Scripting-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## ScriptEngine( name, filepath, *debug? )
no description provided
```GML
// no example provided
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|`name`|undef||
|`filepath`|undef||
|`*debug?`|undef||
## Methods
|Jump To|[`top`](#)|[inherit](#inherit)|[execute_string](#execute_string-expression-)|[execute](#execute-name-)|[load_async](#load_async-filename-reload-period-format-sub-)|[load](#load-filename-reload-format-sub-)|[log](#log-event-)|[get_value](#get_value-key-)|[set_value](#set_value-key-value-)|[get_queue](#get_queue)|
|---|---|---|---|---|---|---|---|---|---|---|
||[**set_queue**](#set_queue-queue-)|[**proceed**](#proceed)|[**is_running**](#is_running)|[**is_waiting**](#is_waiting)|[**is**](#is-type-)|[**toString**](#tostring)|
> ### inherit()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### execute_string( expression )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`expression`|undef||

***
> ### execute( name )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`name`|undef||

***
> ### load_async( filename, reload, period, format, sub )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`filename`|undef||
|`reload`|undef||
|`period`|undef||
|`format`|undef||
|`sub`|undef||

***
> ### load( filename, reload, format, sub )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`filename`|undef||
|`reload`|undef||
|`format`|undef||
|`sub`|undef||

***
> ### log( event )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`event`|undef||

***
> ### get_value( key )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`key`|undef||

***
> ### set_value( key, value )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`key`|undef||
|`value`|undef||

***
> ### get_queue()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### set_queue( queue )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`queue`|undef||

***
> ### proceed()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### is_running()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### is_waiting()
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

Returns `true` if the provided type is ScriptEngine.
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

* manager - No description provided.
* executionStack - No description provided.
* executionStop - No description provided.
* parseQueue - No description provided.
* values - No description provided.
* funcs - No description provided.
* scripts - No description provided.
* errors - No description provided.
* queue - No description provided.
* stack - No description provided.
* wait - No description provided.
* debug - No description provided.
* name - No description provided.
* execution - No description provided.
* event - No description provided.

