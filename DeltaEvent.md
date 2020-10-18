|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## DeltaEvent( FAST.event, delay, parameters, function )
*Implements:* [FrameEvent](https://github.com/Hyomoto/FASTv33/wiki/FrameEvent)

Creates a new event that relies on frame timing, and will run at the given periodicity during the specified event. The FAST.events are:  #### FAST.CREATE, FAST.GAME_END, FAST.ROOM_START, FAST.ROOM_END, FAST.STEP_BEGIN, FAST.STEP, FAST.STEP_END
```GML

event = new DeltaEvent( FAST.STEP, 1, undefined, function() {
    show_debug_message( "Hello World!" );
});
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|FAST.event|`list`|The event to add this to|
|delay|`int`|How many seconds before firing|
|parameters|`mixed`|A value to pass to the function|
|function|`func`|The function to call when the delay has passed|

## Methods
|Jump To|[`top`](#)|
|---|---|


No methods defined.
## Variables
|Jump To|[`top`](#)|
|---|---|
* tick - how many microseconds have passed since event creation/restart.
* tock	* - The number of microseconds after which this event should fire.
