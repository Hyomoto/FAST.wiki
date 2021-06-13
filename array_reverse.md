|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|
|---|---|---|
>## array_reverse( array )
*Returns:* [`array`](`array`)

*Throws:* [InvalidArgumentType](InvalidArgumentType)

Returns a new array with the elements of the provided array reversed.  If an array is not provided, InvalidArgumentType will be thrown.
```GML
array = array_reverse( [0, 1, 2, 3] );

```
```
Output: [3, 2, 1, 0]
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|array|``array``|The array to reverse|
