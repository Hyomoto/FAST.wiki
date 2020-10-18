|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## int_wrap( value, min, max )
*Returns:* int (`..0..`)

Returns the given integer "wrapped" around min and max. This can be used to get overflow behavior out of GML's integer type, but will properly wrap as long as min < max.  >Note: Wrap happens at `max`, thus max is the value that wraps back to min
```GML

var _int = int_wrap( 16, 0, 16 );

show_debug_message( _int );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|value|`undef`|none provided|
|min|`undef`|none provided|
|max|`undef`|none provided|

