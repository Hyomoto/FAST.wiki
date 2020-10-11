The FAST database is a DsTree-based data loading system. It uses a lua-like language to write database files, and supports features such as overwriting, custom data types, inheritance, templating, and macros. It was designed for projects like RPGs that have large amounts of external data, but is also useful for implementing localization.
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
