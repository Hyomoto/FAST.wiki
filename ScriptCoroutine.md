|Jump To|[`Go Back`](undefined)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|-|
>## ScriptCoroutine( script, data )
*Implements:* [__Struct__](__Struct__)

ScriptCoroutine is used by [evaluate_expression](evaluate_expression) and [ScriptEngine](ScriptEngine) for wrapping up [Script](Script)s that yield during execution.  They are typically cleaned up once a function has finished yielding.  This constructor has no error checking to keep it as quick as possible, and should not be necessary outside of it's provided contexts.
## Arguments
|Name|Type|Purpose|
|---|---|---|
|script|`[Script](script)`|A Script|
|data|``struct``|A structure containing script state|

## Methods
|Jump To|[`top`](#)|[**execute**](#execute-_global-)|[**is_yielded**](#is_yielded-)|
|---|---|-|-|
> ### execute( _global )
|Name|Type|Purpose|
|---|---|---|
|_global|undef|No description|

No description.
***
> ### is_yielded(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

No description.
***

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|__Script|`undef`| _script|No description.|
|__Data|`undef`| _data|No description.|
