|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|
|---|---|---|
>## array_combine( arrays... )
*Returns:* [`array`](`array`)

*Throws:* [InvalidArgumentType](InvalidArgumentType)

Returns a new array containing all the elements of the provided arrays.  If any arguments are not an array, InvalidArgumentType will be thrown.
```GML
array_combine( [ 10, 20 ], [ "a, "b" ] );

```
```
Output: [ 10,20,"a","b" ]
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|arrays...|``array``|No description|
