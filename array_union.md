|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|
|---|---|---|
>## array_union( array1, array2 )
*Returns:* [`array`](`array`)

*Throws:* [InvalidArgumentType](InvalidArgumentType)

Returns a union of the provided arrays. This will produce a new array that contains all of the values in every list, except duplicates.  If a provided argument is not an array, InvalidArgumentType will be thrown.
```GML
array_union( [ 10, 20, 30 ], [ 20, 30, 40 ] );

```
```
Output: [ 10,20,30,40 ]
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|array1|``array``|No description|
|array2|``array``|No description|
