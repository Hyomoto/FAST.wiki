|Jump To|[`Go Back`](https://github.com/Hyomoto/FASTv33/wiki/Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## Surface( width, height )
Creates an internally managed surface with some optional optimizations.
```GML
 if ( surface.update() ) {
  surface.set();
    draw_clear( c_white );
  surface.reset();
}
surface.draw( 0, 0 );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|`width`|undef||
|`height`|undef||
## Methods
|Jump To|[`top`](#)|[create](#create)|[resize](#resize-width-height-)|[update](#update-forced-)|[draw](#draw-x-y-)|[draw_part](#draw_part-left-top-right-bottom-x-y-)|[set](#set)|[refresh](#refresh)|[reset](#reset)|[free](#free)|
|---|---|---|---|---|---|---|---|---|---|---|
||[**is**](#is-type-)|
> ### create()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Recreates the internal surface
***
> ### resize( width, height )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`width`|undef||
|`height`|undef||

Resizes the internal surface, will trigger a recreation of the surface.
***
> ### update( forced )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|`forced`|bool|Forces the surface to update, Default: false|

Returns whether or not this surface needs to be updated.  This will return true if the internal surface has not been created, or has been freed, redraw is flagged, or `forced` is set to true.
***
> ### draw( x, y )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`x`|undef||
|`y`|undef||

Draws the surface at the given coordinates
***
> ### draw_part( left, top, right, bottom, x, y )
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|`left`|int|The left side of the part to draw|
|`top`|int|The top side of the part to draw|
|`right`|int|The right side of the part to draw|
|`bottom`|int|The bottom side of the part to draw|
|`x`|undef||
|`y`|undef||

Draws the defined part of the surface at the given coordinates
***
> ### set()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

The same as calling `surface_set_target( surface )`
***
> ### refresh()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

***
> ### reset()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

The same as calling `surface_set_target( surface )`
***
> ### free()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Frees the internal surface.  Note, if you attempt to use the surface again it will be recreated.
***
> ### is( type )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|`type`|struct id|The structure type to compare this against.|

Returns `true` if the provided type is Surface.
***
## Variables
|Jump To|[`top`](#)|
|---|---|

* surface - the internal surface
* width - the width of the surface, note: changing this will _not_ resize the surface! use resize() instead
* height - the width of the surface, note: changing this will _not_ resize the surface! use resize() instead
* redraw - when set to `true`, will trigger a surface redraw on the next frame
