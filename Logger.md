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
|Jump To|[`top`](#)|[**write**](#write-value-)|[**close**](#close)|[**toString**](#toString)|[**is**](#is-name-)|
|---|---|---|---|---|---|
> ### write( value )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|value|`mixed`|The value to write to the output. Will be converted to a string.|

Writes `value` to the outputs. If the string to be written is longer than the max length of the Logger, the string will be split at the nearest space, tab or hyphen.
***
> ### close()
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||

Calls close() on all of the provided outputs.
***
> ### toString()
*Returns:* string (`"string"`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the name of this Logger, for debugging purposes.
***
> ### is( name )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|name|``|: "type", type : "Constructor", desc : "The Constructor to compare this against." }|

Returns `true` if the provided type is Logger.
***

## Variables
|Jump To|[`top`](#)|
|---|---|
* outputs - An array of the outputs this Logger writes to.
* name - The name of this Logger.
* length - The max characters before a string should be split to a new line.
* writeAt - How many entries before save() is called on the outputs. Settings this to 0 will disable this behavior.
* written - How many entries have been written to this Logger since the last save
