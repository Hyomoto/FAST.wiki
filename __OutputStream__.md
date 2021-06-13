|Jump To|[`Go Back`](Core-Index)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|
>## __OutputStream__(  )
*Implements:* [__Struct__](__Struct__)

An output stream provides a generic wrapper for functions that can write to files, the network, the output console, etc... A function that wants to write to an output stream should only have to call write and/or close to complete its operation. The actual stream may contain main more methods or values as needed, but they must implement these two methods to ensure a consistent point of access for write operations.

## Methods
|Jump To|[`top`](#)|[**open**](#open-)|[**write**](#write-)|[**close**](#close-)|[**buffer**](#buffer-)|
|---|---|-|-|-|-|
> ### open(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

No description.
***
> ### write(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

No description.
***
> ### close(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

No description.
***
> ### buffer(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

No description.
***

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|__Buffer|``string``| undefined|The last thing written to the stream|
