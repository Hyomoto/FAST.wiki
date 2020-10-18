|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## StringFormatter( format_rules, _functions )
*Implements:* None

Used to define a set of rules that can be used to format strings, such as stripping off uneccessary characters, and adding line breaks. By default the formatter accepts a few rules, but it is also possible to write your own rule libraries which can then be used instead. The built-in rules are:\n ##### strip, push, pull, ignore, pre_indent, post_indent\n >*NOTE: StringFormatter makes use of dynamic resources, and so should always be destroyed when no longer needed to prevent memory leaks which will slow down and eventually crash your game.*
```GML

var _formatter = new StringFormatter( " :strip,\t:strip" );

show_debug_message( _formatter.format( "  Hello	World!" ) );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|format_rules|`string`|The rules to use when formatting strings|
|_functions|`undef`|none provided|

## Methods
|Jump To|[`top`](#)|[**rules**](#rules-rules-)|[**format**](#format-input-)|
|---|---|---|---|
> ### rules( rules )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|rules|`string`|A comma-separated list of rules to use when formatting the string. The rules are defined as part of the rules library.|

Processes the format into a set of rules the formatter can then use.
***
> ### format( input )
*Returns:* string (`"string"`)
|Name|Type|Purpose|
|---|---|---|
|input|`string`|The string to format|

Takes the input, applies the ruleset, and returns the modified string.
***

## Variables
|Jump To|[`top`](#)|
|---|---|

No variables defined.
