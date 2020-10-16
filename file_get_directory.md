|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## file_get_directory( directory, mask, sub )
Searches the given directory for all matching files, and if sub is `true`, all sub-directories. The list of files is returned in a DsQueue.
```GML

var _files = file_get_directory( working_directory, "*.txt", false );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|directory|`string`|The directory to start searching from.|
|mask|`string`|Ignores files that do not match this mask.|
|sub|`bool`|If `true`, will also search sub-directories.|

