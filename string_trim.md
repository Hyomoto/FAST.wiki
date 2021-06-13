|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|
|---|---|---|
>## string_trim( string, *chars )
*Returns:* [`string`](`string`)

*Throws:* [InvalidArgumentType](InvalidArgumentType)

Trims unwanted characters from the left and right sides of the string.  If chars is not specified tabs and spaces(whitespace) will be removed.  If string or chars is not a string, InvalidArgumentType will be thrown.
```GML
string_trim( "	  Hello World!		" );

```
```
Output: "Hello World!"
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|string|``string``|The string to trim|
|*chars|``string``|optional: The characters to trim|
