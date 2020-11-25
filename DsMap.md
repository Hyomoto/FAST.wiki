|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## DsMap()
*Implements:* None

No description.
```GML
// no example
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|None|||

## Methods
|Jump To|[`top`](#)|[**add**](#add-key-value-)|[**replace**](#replace-key-value-)|[**assume**](#assume-key-value-)|[**empty**](#empty)|[**size**](#size)|[**find**](#find-_key-)|[**first**](#first)|[**next**](#next-_key-)|[**remove**](#remove-_key-)|
|---|---|---|---|---|---|---|---|---|---|---|
[**destroy**](#destroy)|[**read**](#read-_string-)|[**copy**](#copy)|[**toArray**](#toArray)|[**toString**](#toString)|[**is**](#is-name-)|
> ### add( key, value )
*Returns:* mixed
|Name|Type|Purpose|
|---|---|---|
|key|`string`|The key that will be used to retrieve this value.|
|value|`mixed`|The value to be assigned to the key.|

Adds the specified key-value pair to the map.
***
> ### replace( key, value )
*Returns:* mixed
|Name|Type|Purpose|
|---|---|---|
|key|`string`|The key that will be used to retrieve this value.|
|value|`mixed`|The value to be assigned to the key.|

Adds the specified key-value pair if it doesn't exist, and replaces it if it does.
***
> ### assume( key, value )
*Returns:* mixed
|Name|Type|Purpose|
|---|---|---|
|key|`undef`|none provided|
|value|`undef`|to set if key does not have a value already|

If the value read at {key} is undefined, the value at {key} assumes the value of {value}
***
> ### empty()
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns true if the DsMap is empty
***
> ### size()
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the number of elements in the DsMap
***
> ### find( _key )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_key|`undef`|none provided|


***
> ### first()
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||


***
> ### next( _key )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_key|`undef`|none provided|


***
> ### remove( _key )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_key|`undef`|none provided|


***
> ### destroy()
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||


***
> ### read( _string )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|_string|`undef`|none provided|


***
> ### copy()
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||


***
> ### toArray()
*Returns:* array (`[values...]`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the structure as a array.
***
> ### toString()
*Returns:* string (`"string"`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the structure as a string.
***
> ### is( name )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|name|``|: "type", type : "Constructor", desc : "The Constructor to compare this against." }|

Returns `true` if the provided type is DsMap.
***

## Variables
|Jump To|[`top`](#)|
|---|---|
* pointer - none provided
