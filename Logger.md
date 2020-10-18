|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## Logger( name, length, Outputs... )
*Implements:* None

Logger is used to write custom debug and logging routines.  You simply give it a name, a truncation length, and a list of outputs.  The outputs should inherit from [GenericOutput](https://github.com/Hyomoto/FASTv33/wiki/GenericOutput) to ensure compatibility.  A common use is to write something that should appear in the GMS Output window, as well as be written to an external file.  Additionally, the use of multiple loggers allows separating where messages are coming from easily.
```GML

global.debug	= new Logger( "debug", FAST_LOGGER_DEFAULT_LENGTH, System, new FileText( "log/debug.text" ) )

debug.write( "Hello World!" );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|name|`string`|The name of the logger, will be used to differentiate its output|
|length|`intp`|The maximum length of a line before it should wrap|
|Outputs...|`GenericOutput`|The outputs that this Logger will write to|

## Methods
|Jump To|[`top`](#)|[**toString**](#toString)|[**write**](#write-_value-)|[**close**](#close-_value-)|[**clear**](#clear-_value-)|[**is**](#is-type-)|
|---|---|---|---|---|---|---|
> ### toString()
*Returns:* string (`"string"`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the structure as a string.
***
> ### write( _value )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_value|`undef`|none provided|


***
> ### close( _value )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_value|`undef`|none provided|


***
> ### clear( _value )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_value|`undef`|none provided|


***
> ### is( type )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|type|``|: "Constructor", desc : "The Constructor to compare this against.", name : "type" }|

Returns `true` if the provided type is Logger.
***

## Variables
|Jump To|[`top`](#)|
|---|---|
* outputs - none provided
* name - none provided
* length - none provided
* writeAt - none provided
