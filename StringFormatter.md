|Jump To|[`Go Back`](https://github.com/Hyomoto/FASTv33/wiki/Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## StringFormatter( format_rules )
Used to define a set of rules that can be used to format strings, such as stripping off uneccessary characters, and adding line breaks. By default the formatter accepts a few rules, but it is also possible to write your own rule libraries which can then be used instead. The built-in rules are:
 ##### strip, push, pull, ignore, pre_indent, post_indent
 >*NOTE: StringFormatter makes use of dynamic resources, and so should always be destroyed when no longer needed to prevent memory leaks which will slow down and eventually crash your game.*
```GML
var _formatter = new StringFormatter( " :strip,\t:strip" );

show_debug_message( _formatter.format( "  Hello	World!" ) );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|`format_rules`|string|The rules to use when formatting strings|
## Methods
|Jump To|[`top`](#)|[rules](#rules-rules-)|[format](#format-input-)|[destroy](#destroy)|
|---|---|---|---|---|
> ### rules( rules )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`rules`|string|A comma-separated list of rules to use when formatting the string. The rules are defined as part of the rules library.|

Processes the format into a set of rules the formatter can then use.
***
> ### format( input )
*Returns:* string (`"string"`)
|Name|Type|Purpose|
|---|---|---|
|`input`|string|The string to format|

Takes the input, applies the ruleset, and returns the modified string.
***
> ### destroy()
*Returns:* string (`"string"`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Cleans up the internal data structures, allowing the StringFormatter to be garbage-collected safely.
***
## Variables
|Jump To|[`top`](#)|
|---|---|

* functions - the internal function library used for building rulesets
* ruleset - the map containing the current rules in use
* keys - a string containing all of the keys in the map
* last - the last index of the string that was operated on
* flag - an internal flag used for setting formatting state
* input - a package that is passed through the rulesets to operate on the string

