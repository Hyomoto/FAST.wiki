|Jump To|[`Go Back`](Core-Index)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|
>## __InputStream__(  )
*Implements:* [__Struct__](__Struct__)

An input stream is a generic wrapper for functions that need to read from a source such as a file, buffer, network device, etc... A function that wants to read from an input stream should only have to call read, finished and/or close to complete it's operation. The actual stream may contain many more methods and variables, but they must implement these methods to ensure a consistent point of access for read operations.

## Methods
|Jump To|[`top`](#)|[**open**](#open-)|[**read**](#read-)|[**finished**](#finished-)|[**close**](#close-)|[**buffer**](#buffer-)|
|---|---|-|-|-|-|-|
> ### open(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Opens the stream
***
> ### read(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Reads the next chunk of data from the stream
***
> ### finished(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns true if the end of the stream has been reached
***
> ### close(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Closes the stream
***
> ### buffer(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the last chunk of data that was read from the stream
***

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|__Buffer|``string``| undefined|The last thing read from the stream|
