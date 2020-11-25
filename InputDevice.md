|Jump To|[`Go Back`](Input-Handling-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## InputDevice( inputs... )
*Implements:* None

Creates a new input device with the given input characteristics. While most names are not reserved, because of how the internal variables must be assigned.
```GML
// no example
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|inputs...|`string`|The names of the inputs to create on this InputDevice.|

## Methods
|Jump To|[`top`](#)|[**__add_input**](#__add_input-index-_index-)|[**is**](#is-name-)|
|---|---|---|---|
> ### __add_input( index, _index )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|index|`int`|optional: The internal index to bind this input to. Using this argument could cause unexpected crashes.|
|_index|`undef`|none provided|

While the normal way of declaring inputs is to do so when the InputDevice is created, calling add_input() after creation will create the specified input.
***
> ### is( name )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|name|``|: "type", type : "Constructor", desc : "The Constructor to compare this against." }|

Returns `true` if the provided type is InputDevice.
***

## Variables
|Jump To|[`top`](#)|
|---|---|

No variables defined.
