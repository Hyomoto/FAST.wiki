|Jump To|[`Go Back`](Render-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## RenderList()
*Implements:* None

Used to control the draw order of objects.  Objects will be drawn in the order they are added to the list.
```GML

render = new RenderList( instance_id );

render.draw();
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|None|||

## Methods
|Jump To|[`top`](#)|[**add**](#add-ids...-)|[**remove**](#remove-ids...-)|[**draw**](#draw)|
|---|---|---|---|---|
> ### add( ids... )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|ids...|`int`|The instances to add to this list.|

Adds the provided instance ids to the render list.
***
> ### remove( ids... )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|ids...|`int`|The instances to remove from this list.|

Removes the given ids from the list, if they exist.
***
> ### draw()
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||

Calls the draw event on each object in the list, in the order they were added.
***

## Variables
|Jump To|[`top`](#)|
|---|---|
* content - An array. Contains the list of objects which have been added to this list.
