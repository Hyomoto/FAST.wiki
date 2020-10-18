|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## array_quicksort( array, start, end, ascending?, *pivot, *compare )
*Returns:* N/A `undefined`

An array, sort-in-place algorithm. The default pivot is simply the value of the array index, otherwise you can provide a method that will be passed that value and you can choose what it returns. Similarly, the default compare is simply to compare the two values and return which one is larger (if `ascending` is true). However, it can be overridden as well, and is passed the value, pivot value, and `ascending`.  See ArrayString for an example of how to override the pivot and function to change the sort behavior.
```GML

var _array	= [ 10, 4, 15, 23, 12, 4 ];

array_quicksort( _array, 0, array_length( _array ) - 1 );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|array|`array`|the array to be sorted|
|start|`int`|the indice to start sorting at|
|end|`int`|the last indice to sort|
|ascending?|`bool`|whether the sort should be ascending or descending|
|*pivot|`func`|optional: used to override the comparison used in the pivot|
|*compare|`func`|optional: used to override the comparison used when sorting, has format function( _pivot, _value, _ascending )|

