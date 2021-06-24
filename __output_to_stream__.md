|Jump To|[`Go Back`](undefined)|[Arguments](#arguments)|
|---|---|---|
>## __output_to_stream__(  )
*Returns:* [N/A `undefined`](N/A `undefined`)


__output_to_stream__ is a wrapper for the common console output in the GMS IDE. It instantiates itself when called and uses the SystemOutput and syslog macros as simple references. To write to the console simply call `syslog()`.  SystemOutput is an [__OutputStream__](__OutputStream__) and can be used as a valid target for functions that write to an output stream.
## Arguments
|Name|Type|Purpose|
|---|---|---|
