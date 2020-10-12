|Jump To|[`Go Back`](https://github.com/Hyomoto/FASTv33/wiki/Data-Types-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## Timer( format, decimals )
*Includes:* [String()](https://github.com/Hyomoto/FASTv33/wiki/String-(3.3))

Timer provides the difference between two times in your program, when it is created and when it is checked. It can be used to get the elapsed time or as a formatted string.
```GML
var _timer = new Timer( "$S seconds", 2 );

if ( _timer.elapsed() > 100000 ) {
  show_debug_message( string( _timer ) );
}
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|format|string|The display format, $H, $M and $S will be replaced with hours, minutes, and seconds|
|decimals|integer|How many decimals each time should contain|

## Methods
|Jump To|[`top`](#Top)|[reset](#reset)|[elapsed](#elapsed)|[toString](#toString)|[is](#is-type-)|
|---|---|---|---|---|---|
>### reset()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
||||

Resets the elapsed time to the current moment.
***
>### elapsed()
*Returns:* integer (`0..`)
|Name|Type|Purpose|
|---|---|---|
||||

Returns the time elapsed between the start time and now, in microseconds.
***
>### toString()
*Returns:* N/A (`undefined`)
|Name|Type|Purpose|
|---|---|---|
||||

Returns the elapsed time as a formatted StringTime.
***
>### is( type )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|type|struct id|The structure type to compare this against|

Returns `true` if the provided type is Timer.
***
## Variables
|Jump To|[`top`](#Top)|
|---|---|
* start - the moment the timer was last started, either when it was created or the last reset()
* text - the internal StringTime that is used to format the elapsed time