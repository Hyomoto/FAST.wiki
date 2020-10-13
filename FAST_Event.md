|Jump To|[`Go Back`](https://github.com/Hyomoto/FASTv33/wiki/Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## FAST_Event( FAST.event, delay, parameters, function )
Creates a new event that will be run with the given periodicity. The FAST.events are:
 #### FAST.CREATE, FAST.GAME_END, FAST.ROOM_START, FAST.ROOM_END, FAST.STEP_BEGIN, FAST.STEP, FAST.STEP_END
```GML
event = new FAST_Event( FAST.STEP, 30, undefined, function() {
    show_debug_message( "Hello World!" );
});
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|`FAST.event`|list|The event to add this to|
|`delay`|int|How many frames before firing|
|`parameters`|mixed|A value to pass to the function|
|`function`|func|The function to call when the delay has passed|
## Methods
|Jump To|[`top`](#)|[once](#once)|[discard](#discard)|[toString](#tostring)|[is](#is-type-)|
|---|---|---|---|---|---|
> ### once()
*Returns:* `self`
|Name|Type|Purpose|
|---|---|---|
|None|||

Tells the event it should only be run once. Can be called when the event is created, as it will still return the event.
***
> ### discard()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Destroys the event.
***
> ### toString()
*Returns:* string (`"string"`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the event as a string, for debugging.
***
> ### is( type )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|`type`|struct id|The structure type to compare this against.|

Returns `true` if the provided type is FAST_Event.
***
## Variables
|Jump To|[`top`](#)|
|---|---|

* tick - how many frames this event has been alive
* tock - what tick this event should fire on
* repeats - if `true`, will loop after the event fires. otherwise it is discarded.
* func - the function this event calls
* params - the parameters that are passed to the function
* list - the event list this event was added to
* ignore - if `true`, this event will not fire, it will still cycle and/or discard

