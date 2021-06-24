|Jump To|[`Go Back`](Core-Index)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|
>## Stack(  )
*Implements:* [__Struct__](__Struct__)

Am alternative to the built-in stack. It makes use of a simple linked list to provide a fast, cheap, garbage-collected stack.

## Methods
|Jump To|[`top`](#)|[**push**](#push-values...-)|[**pop**](#pop-)|[**top**](#top-)|[**is_empty**](#is_empty-)|[**size**](#size-)|[**toString**](#tostring-)|
|---|---|-|-|-|-|-|-|
> ### push( values... )
*Returns:* `self`
|Name|Type|Purpose|
|---|---|---|
|values...|`mixed`|Values to push|

Adds the values in order to the top of the stack.
***
> ### pop(  )
*Returns:* `mixed` or [EOS](EOS)
|Name|Type|Purpose|
|---|---|---|
|None|||

Pops the value off the top of the stack and returns it.  If the stack is empty, EOS is returned instead.
***
> ### top(  )
*Returns:* `mixed` or [EOS](EOS)
|Name|Type|Purpose|
|---|---|---|
|None|||

Peeks at the top value of the stack and returns it.  If the stack is empty, EOS is returned instead.
***
> ### is_empty(  )
*Returns:* `bool`
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns true if the stack is empty.
***
> ### size(  )
*Returns:* `int`
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the size of the stack.
***
> ### toString(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the contents of the stack as a string
***

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|__pool__|`undef`| new ObjectPool()|No description.|
|EOS|`[strict](strict)`| {}|A value that is returned when the stack is empty|
|__Stack|``struct``| undefined|A pointer to the next node in the stack|
|__Size|``int``| 0|The number of nodes in the stack|
