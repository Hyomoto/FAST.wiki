|Jump To|[`Go Back`](undefined)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## __IterableList__(  )
*Implements:* [__Struct__](__Struct__)

IterableList is a template for building iterable lists.  This allows them to be used in a consistent way throughout the library and your program.  If you wish to create your own implementation, simply inherit it and overload the first seven methods.
## Arguments
|Name|Type|Purpose|
|---|---|---|

## Methods
|Jump To|[`top`](#)|[**index**](#index-i-)|[**next**](#next-i-)|[**push**](#push-v-)|[**insert**](#insert-i-v-)|[**replace**](#replace-i-v-)|[**pop**](#pop-i-)|[**clear**](#clear-)|[**size**](#size-)|[**swap**](#swap-first-second-)|[**remove**](#remove-value-)|[**count**](#count-value-Counts-)|[**filter**](#filter-key-func-)|[**sort**](#sort-sorttype_or_function-)|[**unique**](#unique-func-)|[**union**](#union-list-func-)|[**intersection**](#intersection-func-_f-)|[**difference**](#difference-func-_f-)|[**reverse**](#reverse-)|[**shuffle**](#shuffle-_rand-)|[**find**](#find-value...-func-)|[**contains**](#contains-value...-_f-)|[**copy**](#copy-)|[**is_empty**](#is_empty-)|[**remove_duplicates**](#remove_duplicates-_false-)|[**order**](#order-_sort_or_func-)|[**from_array**](#from_array-_a-)|[**to_array**](#to_array-func-)|[**from_JSON**](#from_json-JSON_string-)|[**to_JSON**](#to_json-)|[**toString**](#tostring-)|[**__Search**](#__search-_value-_func-)|
|---|---|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
> ### index( i )
|Name|Type|Purpose|
|---|---|---|
|i|`undef`|No description|

No description.
***
> ### next( i )
|Name|Type|Purpose|
|---|---|---|
|i|`undef`|No description|

No description.
***
> ### push( v )
|Name|Type|Purpose|
|---|---|---|
|v|`undef`|No description|

No description.
***
> ### insert( i, v )
|Name|Type|Purpose|
|---|---|---|
|i|`undef`|No description|
|v|`undef`|No description|

No description.
***
> ### replace( i, v )
|Name|Type|Purpose|
|---|---|---|
|i|`undef`|No description|
|v|`undef`|No description|

No description.
***
> ### pop( i )
|Name|Type|Purpose|
|---|---|---|
|i|`undef`|No description|

No description.
***
> ### clear(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

No description.
***
> ### size(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

No description.
***
> ### swap( first, second )
|Name|Type|Purpose|
|---|---|---|
|first|`int`|The first position|
|second|`int`|The second position|

Swaps the position of the two elements.
***
> ### remove( value )
|Name|Type|Purpose|
|---|---|---|
|value|`mixed`|The value to be removed|

Removes the first item in the list that matches value.  If no such value exists, a ValueNotFound will be returned.
***
> ### count( value, Counts )
|Name|Type|Purpose|
|---|---|---|
|value|`mixed`|The value to count|
|Counts|`undef`|the number of occurences of value in the list.|

No description.
***
> ### filter( key, func )
|Name|Type|Purpose|
|---|---|---|
|key|`mixed`|No description|
|func|`method`|If true,|

Returns a new (#LinkedList) containing all entires that match the key.  If func is defined, this value will be passed along with the index key.  Returning true will add that value to the final list.
***
> ### sort( sorttype_or_function )
|Name|Type|Purpose|
|---|---|---|
|sorttype_or_function|`undef`|The sort type (true for ascending, false for descending) or a function to use for sorting.|

Sorts the list according to the given rules
***
> ### unique( *func )
|Name|Type|Purpose|
|---|---|---|
|*func|`method`|optional: A function to determine comparison|

Returns a new (#$SELF$) containing all of the unique entires in this list.  If func is provided, the comparison will be done against the results of the function.  If this value is not a method, InvalidArgumentType will be thrown.
***
> ### union( list, *func )
|Name|Type|Purpose|
|---|---|---|
|list|`Mixed`|The list to combine with|
|*func|`method`|optional: A function to determine comparison|

Returns a new (#$SELF$) combining all unique entries in this list and list.  If func is provided, the comparison will be done against the results of the function.  If this value is not a method, InvalidArgumentType will be thrown.
***
> ### intersection( *func, _f )
|Name|Type|Purpose|
|---|---|---|
|*func|`method`|optional: A function to determine comparison|
|_f|`undef`|No description|

Returns a new (#$SELF$) containing all of the entries shared with list.  If func is provided, the comparison will be done against the results of the function.  If this value is not a method, InvalidArgumentType will be thrown.
***
> ### difference( *func, _f )
|Name|Type|Purpose|
|---|---|---|
|*func|`method`|optional: A function to determine comparison|
|_f|`undef`|No description|

Returns a new (#$SELF$) containing all of the entires not in the list.  If func is provided, the comparison will be done against the results of the function.  If this value is not a method, InvalidArgumentType will be thrown.
***
> ### reverse(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Reverses the order of the internal elements
***
> ### shuffle( _rand )
|Name|Type|Purpose|
|---|---|---|
|_rand|`undef`|No description|

Shuffles the elements of the array in a random order using a Fischer-Yates shuffle.
***
> ### find( value..., *func )
|Name|Type|Purpose|
|---|---|---|
|value...|`mixed`|The value to find|
|*func|`method`|optional: The function to use to check for matches|

Checks if the value exists in this list.  If it does not, a ValueNotFound error will be returned.  This can be check with the error_type() function.  If func is provided, the return of that function will be used for comparison.  If func is not a method, InvalidArgumentType will be thrown.
***
> ### contains( value..., _f )
|Name|Type|Purpose|
|---|---|---|
|value...|`mixed`|The value(s) to check for|
|_f|`undef`|No description|

Returns true if the list contains all of the given values
***
> ### copy(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns a copy of this linked list
***
> ### is_empty(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns if the list is empty
***
> ### remove_duplicates( _false )
|Name|Type|Purpose|
|---|---|---|
|_false|`undef`|No description|

If false, duplicates will not be added.
***
> ### order( _sort_or_func )
|Name|Type|Purpose|
|---|---|---|
|_sort_or_func|`undef`|No description|

If true, list will be sorted on push.
***
> ### from_array( _a )
|Name|Type|Purpose|
|---|---|---|
|_a|`undef`|No description|

Populates this structure with values from the given array
***
> ### to_array( *func )
|Name|Type|Purpose|
|---|---|---|
|*func|`method`|If provided, is used to populate the array.|

Returns this list as an array.  If func is defined, the value is passed into the function and the return is written instead.  If func is provided, but not a method, InvalidArgumentType is thrown.
***
> ### from_JSON( JSON_string )
|Name|Type|Purpose|
|---|---|---|
|JSON_string|`string`|The string to convert into a list|

Takes the provided string and uses it to populate the list.  If a string is not provided, InvalidArgumentType is thrown.  If the string does not convert into an array UnexpectedTypeMismatch will be thrown.
***
> ### to_JSON(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns this list as a JSON string
***
> ### toString(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Converts this structure into a string and returns it.
***
> ### __Search( _value, _func )
|Name|Type|Purpose|
|---|---|---|
|_value|`undef`|No description|
|_func|`undef`|No description|

No description.
***

## Variables
|Jump To|[`top`](#)|
|---|---|
* static - No description.
* __Dupes - No description.
* __Self - No description.
* __OrderedBy - No description.
