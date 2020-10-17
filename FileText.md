|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## FileText( filename, read_only?, new? )
*Implements:* [File](https://github.com/Hyomoto/FASTv33/wiki/File)

Used for creating, reading and saving text files. Files are written on a per-line basis, and calling read() will return the next line in the file.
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
|Jump To|[`top`](#)|[**save**](#save-append-)|
|---|---|---|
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

No variables defined.
