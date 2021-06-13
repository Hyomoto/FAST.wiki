|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|
|---|---|---|
>## error_type( error )
*Returns:* [[undefined](undefined) or [__Error__](__Error__)]([undefined](undefined) or [__Error__](__Error__))


Returns the type of the provided error.  If the value is _not_ an error, undefined will be returned.
```GML
var _index = array_binary_search( [ 1, 2, 3 ], "dog" );

if ( error_type( _index ) == ValueNotFound ) { _index = -1; }

```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|error|`[__Error__](__error__)`|The error to check|
