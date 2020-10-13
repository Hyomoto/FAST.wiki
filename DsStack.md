|Jump To|[`Go Back`](https://github.com/Hyomoto/FASTv33/wiki/Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## DsStack( values... )
*Implements:* [DsChain()](https://github.com/Hyomoto/FASTv33/wiki/DsChain)

A garbage-collected stack.
```GML
stack = new DsStack()

stack.push( "Hello!" )
show_debug_message( stack.pop() );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|`values...`|mixed|The initial values to be pushed to the stack.|
## Methods
|Jump To|[`top`](#)|[push](#push-values...-)|[top](#top-values...-)|[pop](#pop-values...-)|[is](#is-type-)|
|---|---|---|---|---|---|
> ### push( values... )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`values...`|mixed|The values to be pushed onto the stack.|

***
> ### top( values... )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`values...`|mixed|Returns the value on top of the stack.|

***
> ### pop( values... )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`values...`|mixed|Removes the value on top of the stack and returns it.|

***
> ### is( type )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|`type`|struct id|The structure type to compare this against.|

Returns `true` if the provided type is DsStack.
***
## Variables
|Jump To|[`top`](#)|
|---|---|

No variables for this structure.

