|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## array_contains( array, value )
*Returns:* array (`[values...]`)

Returns the index of the first found instance of `value` in `array`.  If it does not exist, returns `-1` instead.
```GML

var _contains	= array_contains( [ "eggs", "bread", "milk" ], "bread" );

show_debug_message( _contains );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|array|`array`|none provided|
|value|`mixed`|none provided|

