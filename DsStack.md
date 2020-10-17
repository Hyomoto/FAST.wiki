|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## DsStack( values... )
*Implements:* [DsChain](https://github.com/Hyomoto/FASTv33/wiki/DsChain)

A garbage-collected stack.
```GML

stack = new DsStack()

stack.push( "Hello!" )
show_debug_message( stack.pop() );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|values...|`mixed`|The initial values to be pushed to the stack.|

## Methods
|Jump To|[`top`](#)|[**push**](#push-values...-)|[**top**](#top-values...-)|[**pop**](#pop-values...-)|[**copy**](#copy)|[**is**](#is-_data_type-)|
|---|---|---|---|---|---|---|
> ### push( values... )
*Returns:* N/A 'undefined`
|Name|Type|Purpose|
|---|---|---|
|values...|`mixed`|The values to be pushed onto the stack.|

no description provided
***
> ### top( values... )
*Returns:* N/A 'undefined`
|Name|Type|Purpose|
|---|---|---|
|values...|`mixed`|Returns the value on top of the stack.|

no description provided
***
> ### pop( values... )
*Returns:* N/A 'undefined`
|Name|Type|Purpose|
|---|---|---|
|values...|`mixed`|Removes the value on top of the stack and returns it.|

no description provided
***
> ### copy()
*Returns:* [DsStack](https://github.com/Hyomoto/FASTv33/wiki/DsStack)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns a copy of this DsStack.
***
> ### is( _data_type )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_data_type|`undef`|none provided|

No description.
***

## Variables
|Jump To|[`top`](#)|
|---|---|

No variables defined.
