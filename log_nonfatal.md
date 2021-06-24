|Jump To|[`Go Back`](Logging-Index)|[Arguments](#arguments)|
|---|---|---|
>## log_nonfatal( id, event, values... )
*Returns:* [N/A `undefined`](N/A `undefined`)


Writes `values...` to the system output and log/nonfatal.txt when ERROR_LEVEL >= ERROR_NONFATAL
```GML
log_debug( id, "load", "Could not load, ", _value, ". File doesn't exist." )

```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|id|`[intp](intp)`|the source instance, should be an instance|
|event|``string``|the name of the event that should be logged|
|values...|``mixed``|any number of values|
