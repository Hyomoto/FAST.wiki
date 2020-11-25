|Jump To|[`Go Back`]()|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## PointerInterface( shape )
*Implements:* None

An abstract interface for building pointers, see [PointerSimpleMouse](https://github.com/Hyomoto/FASTv33/wiki/PointerSimpleMouse) for an example of how to extend it into a concrete implementation.
```GML
// no example
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|shape|`[InputShape](https://github.com/Hyomoto/FASTv33/wiki/InputShape)`|The shape of this input interface|

## Methods
|Jump To|[`top`](#)|[**change_state**](#change_state-_state-_event-_x-_y-)|[**update**](#update-_x-_y-_force-)|[**draw**](#draw-_x-_y-)|[**is**](#is-name-)|
|---|---|---|---|---|---|
> ### change_state( _state, _event, _x, _y )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_state|`undef`|none provided|
|_event|`undef`|none provided|
|_x|`undef`|none provided|
|_y|`undef`|none provided|


***
> ### update( _x, _y, _force )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_x|`undef`|none provided|
|_y|`undef`|none provided|
|_force|`undef`|none provided|


***
> ### draw( _x, _y )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_x|`undef`|none provided|
|_y|`undef`|none provided|


***
> ### is( name )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|name|``|: "type", type : "Constructor", desc : "The Constructor to compare this against." }|

Returns `true` if the provided type is PointerInterface.
***

## Variables
|Jump To|[`top`](#)|
|---|---|
* shape - The internal Shape.
* state - The state of the interface.
