|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## include( object_index )
*Returns:* N/A `undefined`

Will run the current event from `object_index`.  For example, if called during the step event, this would inject the step event from the given object into the current code.  This allows you to treat objects like components, and share their code easily without relying on inheritance.
```GML

include( oInclude );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|object_index|`int`|The object to inject the current event from.|

