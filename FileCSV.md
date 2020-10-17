|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## FileCSV( filename, read_only?, new? )
*Implements:* [File](https://github.com/Hyomoto/FASTv33/wiki/File)

Used for creating, reading and save CSV files. Files are written on a per-column basis, and you must use writeln() to advance to a new row.
```GML

var _csv = new FileCSV( "my.csv", true, true );

_csv.write( "Sword", 10, 10 );
_csv.writeln( "Armor", 20, 30 );

_csv.close();
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|filename|`string`|the name of the file to open|
|read_only?|`bool`|optional: whether this file should allow writing to. Default: true|
|new?|`bool`|optional: whether this file should be blank. Default: false|

## Methods
|Jump To|[`top`](#)|[**read**](#read)|[**write**](#write-values...-)|[**writeln**](#writeln)|[**readln**](#readln)|[**eol**](#eol)|[**save**](#save-append-)|
|---|---|---|---|---|---|---|---|
> ### read()
*Returns:* real (`0.00`), string (`"string"`), or `undefined`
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
> ### readln()
*Returns:* N/A 'undefined`
|Name|Type|Purpose|
|---|---|---|
|None|||

Advances the read position to the next line
***
> ### eol()
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns `true` if the end of the current line has been reached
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
