|Jump To|[`Go Back`](undefined)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|-|
>## ScriptFunctionWrapper( script_function )
*Implements:* [__Struct__](__Struct__)

When FAST_SCRIPT_PROTECT_FUNCTIONS is true, fscript will reject function calls if they are not wrapper in ScriptFunctionWrapper.  This struct marks them as safe-for-execution.  This is to prevent malicious code injection via external scripts and modding and allows the script engine to be properly sandboxed.
```GML
var _scope = {
  print: new SafeScript( show_debug_message )
}
script.execute( _scope );

```
```
Output: `print` would be usable as a function alias for show_debug_message in the executed script
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|script_function|``int``|A GMS script function|

## Methods
|Jump To|[`top`](#)|[**toString**](#tostring-)|
|---|---|-|
> ### toString(  )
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
|__Value|`undef`| _value|No description.|
