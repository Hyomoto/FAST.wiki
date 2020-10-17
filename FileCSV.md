|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## FileCSV( filename, read_only?, new? )
*Implements:* [File](https://github.com/Hyomoto/FASTv33/wiki/File)

no description provided
```GML
// no example provided
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|filename|`string`|the name of the file to open|
|read_only?|`bool`|optional: whether this file should allow writing to. Default: true|
|new?|`bool`|optional: whether this file should be blank. Default: false|

## Methods
|Jump To|[`top`](#)|[**read**](#read)|[**write**](#write-values...-)|[**writeln**](#writeln)|[**save**](#save-append-)|
|---|---|---|---|---|---|
> ### read()
*Returns:* string (`"string"`), or `undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||

Reads the next value in the file, if it exists, otherwise returns `undefined`.
***
> ### write( values... )
*Returns:* N/A 'undefined`
|Name|Type|Purpose|
|---|---|---|
|values...|`mixed`|The values to write to the file|

Writes `value` to the end of the file
***
> ### writeln()
*Returns:* N/A 'undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||

Starts a new line in the file.
***
> ### save( append )
*Returns:* N/A 'undefined`
|Name|Type|Purpose|
|---|---|---|
|append|`bool`|Whether to append or rewrite the file.|

Saves the file to disk.  If append is `true`, entries will be appended after the last position the file was written from.
***

## Variables
|Jump To|[`top`](#)|
|---|---|
* writeIndex - none provided
* readIndex - none provided
