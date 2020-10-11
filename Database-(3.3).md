Database provides a JSON-like language with many convenience features for writing external databases. This includes static values, inheritance and templating, as well as the ability to specify custom data types to make it easy to meet custom demands. The data is loaded into a DsTree from FAST Core which allows seeking the data via string paths, ie: database.get( "enemies.goblin.health" ). This module was written with large data sets in mind, such as RPGs or strategy games where tweaking values on large data sets can be tiresome. Since databases can also be re-loaded during runtime, you can make changes and see them reflected immediately without recompiling, and these changes will be persistent.  However, it also effective for localization. Since strings can be looked up via keys, it's possible to simply load the database of strings you want to use for the current language.
## Structures
FileFAST( filename, \*read_only?, \*new? )
* filename - the name of the file to load
* read_only - default: false
* new - default: false, creates a new, blank FAST database file
```GML
var _file = new FileFAST( "database.db", true, false );
```
Implements File Handling: File.

FileFAST is used to format the human readable, and writable FAST database files into one the database loader can parse.  It contains a database-specific StringFormatter, as well as support for comments and the #include file tag.  Lastly, it wraps up the line data with information about which file and line it originally came from to provide better error reporting when problems are encountered while loading.
### Methods
* fragment( string, file, line ) - returns the format used when writing to this file
* toString() - returns the last file and line read from, this may not reflect the parent file if an included entry was last read, used for debugging
### Variables
* FASTformatter - static, returns the StringFormatter used to parse the file.
* name - returns the name of the file the last line read belonged to
* line - returns the line of the file the last line read belonged to
* includes - how many #include files were loaded into this FileFAST
