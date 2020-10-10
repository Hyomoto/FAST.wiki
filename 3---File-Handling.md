# File Handling
The File interface is designed to open a file, read its contents into an internal data structure, and then close the file.  This allows for files read into the game to be manipulated more easily, and provides a consistent interface no matter what format the file that is being read from may be written in.
## File( filename, \*read_only )
```GML
var _file = new File( "filename" );

while ( _file.eof() == false ) {
  var _read = _file.read();
}
```
The File interface provides a common framework to seek, open, write to, and save files.
* reset() - Returns file progress to the start.
* exists( a ) - Returns if file a exists.
* read() - Returns the next readable piece of the file.
* peek( a ) - Returns the value at position a of the file, or undefined if it doesn't exist.
* poke( a, b ) - Writes b to position a of the file, if it exists.
* remaining() - Returns how much of the file is left to read.
* eof() - Returns if the end of the file has been reached.
* close() - Attempts to write this file to the disk, replacing the one originally read from. If read_only was true, this operation should always fail.
* discard() - Discards this file without writing any changes to the disk.
* clear() - Erases the contents of this file.
* toArray() - Returns this file as an array.
* toString() - Returns the name of the source file and lines read, used for debugging.
### FileText( filename, read_only )
Provides a file wrapper for reading from, and writing to, plain text files. Implements File.