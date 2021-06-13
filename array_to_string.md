|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|
|---|---|---|
>## array_to_string( array, *divider )
*Returns:* [`string`](`string`)

*Throws:* [InvalidArgumentType](InvalidArgumentType)

Returns the entries in array converted to a string using `divider` to separate them.  If an array is not provided or the divider is not a string, InvalidArgumentType will be thrown.
## Arguments
|Name|Type|Purpose|
|---|---|---|
|array|``array``|The array to convert|
|*divider|``string``|The divider to use, default: " "|
