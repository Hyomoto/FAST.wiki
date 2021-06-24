|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|-|
>## __Stream__( type )
*Implements:* [__Struct__](__Struct__)

The stream type incorporates both __InputStream__ and __OutputStream__ to allow reading and writing to the same source, while maintaining compatibility with functions that require a stream.  However, stream does _not_ have the __Stream__ type!  This type is used to indicate data types that can utilize __Stream__.
## Arguments
|Name|Type|Purpose|
|---|---|---|
|type|`[__Stream__](__stream__)`|A struct that can utilize the stream class|

## Methods
|Jump To|[`top`](#)|[**read**](#read-)|[**write**](#write-)|[**open**](#open-s-)|[**close**](#close-)|[**finished**](#finished-)|[**buffer**](#buffer-)|[**is_open**](#is_open-)|
|---|---|-|-|-|-|-|-|-|
> ### read(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Reads the next chunk of data from the stream
***
> ### write(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Writes a chunk of data to the stream
***
> ### open( s )
*Returns:* `self`

*Throws:* [IllegalStreamOperation](IllegalStreamOperation)
|Name|Type|Purpose|
|---|---|---|
|s|undef|No description|

Opens the stream.  This should facilitate re-opening a closed source if no arguments are provided.
***
> ### close(  )
*Returns:* `self`

*Throws:* [IllegalStreamOperation](IllegalStreamOperation)
|Name|Type|Purpose|
|---|---|---|
|None|||

Closes the stream
***
> ### finished(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns true if the stream has nothing left to read
***
> ### buffer(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the last value read/written to this stream
***
> ### is_open(  )
*Returns:* `bool`
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns true if the stream is currently open and available for reading.
***

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|__Id|``int``| _type	== undefined ? undefined : _type|The stream source that has been opened for reading|
|__Source|``string``| _type == undefined ? "<undef>" : instanceof( _type )|A name that can be used to identify the stream source|
|__Buffer|``string``| undefined|The last thing read from\written to the stream|
