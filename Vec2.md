|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## Vec2( x, y )
*Implements:* None

A simple, garbage-collected two-dimensional vector.
```GML

var _vec2 = new Vec2( 32, 20 );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|x|`real`|The x position in this vector|
|y|`real`|The y position in this vector|

## Methods
|Jump To|[`top`](#)|[**set**](#set-x-y-)|[**len**](#len)|[**lensqr**](#lensqr)|[**add**](#add-Vec2-)|[**multiply**](#multiply-Vec2-)|[**divide**](#divide-Vec2-)|[**dot**](#dot-Vec2-)|[**cross**](#cross-Vec2-)|[**dist_to**](#dist_to-Vec2-)|
|---|---|---|---|---|---|---|---|---|---|---|
[**dist_to_sqr**](#dist_to_sqr-Vec2-)|[**normalize**](#normalize)|[**toArray**](#toArray)|[**toString**](#toString)|[**is**](#is-name-)|
> ### set( x, y )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|x|`real`|The x position to set this vector|
|y|`real`|The y position to set this vector|

Used to set both the x and y coordinates in this vector with a single method.
***
> ### len()
*Returns:* real (`0.00`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Used to get the vectors length.
***
> ### lensqr()
*Returns:* real (`0.00`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Used to get the vectors squared length.
***
> ### add( Vec2 )
*Returns:* Vec2
|Name|Type|Purpose|
|---|---|---|
|Vec2|`Vec2`|The vector to subtract from this one.|


***
> ### multiply( Vec2 )
*Returns:* Vec2
|Name|Type|Purpose|
|---|---|---|
|Vec2|`Vec2`|The vector to multiply this one component wise with.|


***
> ### divide( Vec2 )
*Returns:* Vec2
|Name|Type|Purpose|
|---|---|---|
|Vec2|`Vec2`|The vector to divide this one one component wise by.|


***
> ### dot( Vec2 )
*Returns:* real (`0.00`)
|Name|Type|Purpose|
|---|---|---|
|Vec2|`Vec2`|The vector to get the dot product with.|


***
> ### cross( Vec2 )
*Returns:* Vec2
|Name|Type|Purpose|
|---|---|---|
|Vec2|`Vec2`|The vector to get the cross product with.|


***
> ### dist_to( Vec2 )
*Returns:* real (`0.00`)
|Name|Type|Purpose|
|---|---|---|
|Vec2|`Vec2`|The vector to get the distance to.|


***
> ### dist_to_sqr( Vec2 )
*Returns:* real (`0.00`)
|Name|Type|Purpose|
|---|---|---|
|Vec2|`Vec2`|The vector to get the squared distance to.|


***
> ### normalize()
*Returns:* Vec2
|Name|Type|Purpose|
|---|---|---|
|None|||

Used to normalise the vector to unit length.
***
> ### toArray()
*Returns:* array (`[ x, y ]`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns this vector as an array.
***
> ### toString()
*Returns:* string ("x, y")
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns this vector as a comma-separated string value pair.
***
> ### is( name )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|name|``|: "type", type : "Constructor", desc : "The Constructor to compare this against." }|

Returns `true` if the provided type is Vec2.
***

## Variables
|Jump To|[`top`](#)|
|---|---|
* x - the x position of this vector
* y - the y position of this vector
