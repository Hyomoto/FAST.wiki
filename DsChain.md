|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## DsChain()
*Implements:* None

inheritable template, provides a standardized interface for dealing with linked /		data structures
```GML
// no example
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|None|||

## Methods
|Jump To|[`top`](#)|[**ChainLink**](#ChainLink-value-)|[**clear**](#clear)|[**empty**](#empty)|[**size**](#size)|[**copy**](#copy-the-the-the-)|[**toArray**](#toArray)|[**toString**](#toString-divider-)|[**is**](#is-type-)|
|---|---|---|---|---|---|---|---|---|---|
> ### ChainLink( value )
*Returns:* ChainLink
|Name|Type|Purpose|
|---|---|---|
|value|`mixed`|The value to store|

A structure for holding and linking values as part of a DsChain.
***
> ### clear()
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||

Clears the chain, removing all links.
***
> ### empty()
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns `true` if the structure has no links.
***
> ### size()
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the number of links in the structure.
***
> ### copy( the, the, the )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|the|`Struct`|structure that will be copied to, or `undefined` if a new one should be created|
|the|`constructor`|type of structure that should be created if one isn't provided|
|the|`string`|function that should be called to populate the new structure|

Returns a copy of this DsChain, or copies to `target` if provided. / #returns struct
***
> ### toArray()
*Returns:* array (`[values...]`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the structure as a array.
***
> ### toString( divider )
*Returns:* string (`"string"`)
|Name|Type|Purpose|
|---|---|---|
|divider|`string`|optional: The divider between each element. Default: ", "|

Returns a comma-separated string(by default) of all values in the array.
***
> ### is( type )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|type|``|: "Constructor", desc : "The Constructor to compare this against.", name : "type" }|

Returns `true` if the provided type is DsChain.
***

## Variables
|Jump To|[`top`](#)|
|---|---|
* chain - the first link the chain
* links - the number of links in the chain
