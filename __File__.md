|Jump To|[`Go Back`](Core-Index)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|
>## __File__(  )
*Implements:* [__Struct__](__Struct__)

The file struct provides a framework for building new file types.  It's important to note that files do not inherit from input or output streams, and must be included manually to allow them to be used with input and output functions.  FileText demonstrates the requirements to properly implement a file as both an input and output stream.

## Methods
|Jump To|[`top`](#)|[**read**](#read-)|[**write**](#write-)|[**open**](#open-_filename-)|[**close**](#close-)|[**finished**](#finished-)|[**buffer**](#buffer-)|[**is_open**](#is_open-)|
|---|---|-|-|-|-|-|-|-|
> ### read(  )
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
> ### open( _filename )
|Name|Type|Purpose|
|---|---|---|
|_filename|undef|No description|

No description.
***
> ### close(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

No description.
***
> ### finished(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

No description.
***
> ### buffer(  )
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the last value read/written to this file
***
> ### is_open(  )
*Returns:* `bool`
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns true if the file is currently open and available for reading.
***

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|__Id|``int``| undefined|The file current opened for reading|
|__Filename|``string``| undefined|The name of the currently open files|
|__Buffer|``string``| undefined|The last thing read from\written to the stream|
