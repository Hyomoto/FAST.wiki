|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|
|---|---|---|
>## string_explode( string, divider, *trim )
*Returns:* [`array`](`array`)

*Throws:* [InvalidArgumentType](InvalidArgumentType)

Breaks the input string up based on divider and returns the results as an array.  If trim is true, whitespace will also be trimmed from each element. If a non-string is provided for string or divider, or a non-number for trim, InvalidArgumentType will be thrown.
```GML
string_explode( "cat, bat, rat, hat", "," );

```
```
Output: [ "cat","bat","rat","hat" ]
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|string|``string``|The string to explode|
|divider|``string``|The character(s) to use to break up the string|
|*trim|``bool``|optional: Whether to trim whitespace from each item|
