|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|
|---|---|---|
>## array_unique( array )
*Returns:* [`array`](`array`)

*Throws:* [InvalidArgumentType](InvalidArgumentType)

Returns a new array that contains the unique elements of `array`.  If an array is not provided, InvalidArgumentType will be thrown.
```GML
array_unique( [ 10, 10, 20, 20, 30 ] );

```
```
Output: [ 10,20,30 ]
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|array|``array``|No description|
