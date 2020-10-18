|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## file_get_directory( directory, mask, sub )
*Returns:* [DsQueue](https://github.com/Hyomoto/FASTv33/wiki/DsQueue)

Searches the given directory for all matching files, and if sub is `true`, all sub-directories and returns them in a [DsQueue](https://github.com/Hyomoto/FASTv33/wiki/DsQueue)
```GML

var _files = file_get_directory( working_directory, "*.txt", false );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|directory|`string`|The directory to start searching from.|
|mask|`string`|Ignores files that do not match this mask.|
|sub|`bool`|If `true`, will also search sub-directories.|

