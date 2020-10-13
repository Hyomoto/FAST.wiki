|Jump To|[`Go Back`](https://github.com/Hyomoto/FASTv33/wiki/Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## DsChain()
inheritable template, provides a standardized interface for dealing with linked /		data structures
```GML
// no example provided
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|None|||

## Methods
|Jump To|[`top`](#)|[ChainLink](#chainlink-value-)|[clear](#clear)|[empty](#empty)|[size](#size)|[toArray](#toarray)|[toString](#tostring-divider-)|[is](#is-type-)|
|---|---|---|---|---|---|---|---|---|
> ### ChainLink( value )
*Returns:* ChainLink
|Name|Type|Purpose|
|---|---|---|
|`value`|mixed|The value to store|

A structure for holding and linking values as part of a DsChain.
***
> ### clear()
*Returns:* ChainLink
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
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the number of links in the structure.
***
> ### toArray()
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the structure as a array.
***
> ### toString( divider )
*Returns:* string (`"string"`)
|Name|Type|Purpose|
|---|---|---|
|`divider`|string|optional: The divider between each element. Default: ", "|

Returns a comma-separated string(by default) of all values in the array.
***
> ### is( type )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|`type`|struct id|The structure type to compare this against.|

Returns `true` if the provided type is DsChain.
***
## Variables
|Jump To|[`top`](#)|
|---|---|

* chain - the first link the chain
* links - the number of links in the chain

