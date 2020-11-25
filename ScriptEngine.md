|Jump To|[`Go Back`](Scripting-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## ScriptEngine( name, filepath, *debug? )
*Implements:* None

No description.
```GML
// no example
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|name|`undef`|none provided|
|filepath|`undef`|none provided|
|*debug?|`undef`|none provided|

## Methods
|Jump To|[`top`](#)|[**inherit**](#inherit)|[**execute_string**](#execute_string-_expression-)|[**execute**](#execute-_name-)|[**load_async**](#load_async-_filename-_reload-_period-_format-_sub-)|[**load**](#load-_filename-_reload-_format-_sub-)|[**log**](#log-_event-)|[**get_value**](#get_value-_key-)|[**set_value**](#set_value-_key-_value-)|[**get_queue**](#get_queue)|
|---|---|---|---|---|---|---|---|---|---|---|
[**set_queue**](#set_queue-_queue-)|[**proceed**](#proceed)|[**is_running**](#is_running)|[**is_waiting**](#is_waiting)|[**is**](#is-name-)|[**toString**](#toString)|
> ### inherit()
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||


***
> ### execute_string( _expression )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_expression|`undef`|none provided|


***
> ### execute( _name )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_name|`undef`|none provided|


***
> ### load_async( _filename, _reload, _period, _format, _sub )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_filename|`undef`|none provided|
|_reload|`undef`|none provided|
|_period|`undef`|none provided|
|_format|`undef`|none provided|
|_sub|`undef`|none provided|


***
> ### load( _filename, _reload, _format, _sub )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_filename|`undef`|none provided|
|_reload|`undef`|none provided|
|_format|`undef`|none provided|
|_sub|`undef`|none provided|


***
> ### log( _event )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_event|`undef`|none provided|


***
> ### get_value( _key )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_key|`undef`|none provided|


***
> ### set_value( _key, _value )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_key|`undef`|none provided|
|_value|`undef`|none provided|


***
> ### get_queue()
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||


***
> ### set_queue( _queue )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_queue|`undef`|none provided|


***
> ### proceed()
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||


***
> ### is_running()
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||


***
> ### is_waiting()
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||


***
> ### is( name )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|name|``|: "type", type : "Constructor", desc : "The Constructor to compare this against." }|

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
* manager - none provided
* executionStack - none provided
* executionStop - none provided
* parseQueue - none provided
* values - none provided
* funcs - none provided
* scripts - none provided
* errors - none provided
* queue - none provided
* stack - none provided
* wait - none provided
* debug - none provided
* name - none provided
* execution - none provided
* event - none provided
