|Jump To|[`Go Back`](Core-Index)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|
>## __Struct__(  )
The struct base implements a type checking system and __Self__ access for inherited constructors.  The __Type__ feature allows constructors to be looked up by their implement chains rather than plain text function name.  Using `struct_type( self, __Struct__ )` will return false because the implementation of __Type__ is sufficient evidence.  The __Self__ variable will return the asset id that the final struct was created from.

## Methods
|Jump To|[`top`](#)|
|---|---|

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|__Type__|`undef`| { add: function( _type ) { variable_struct_set( self, string( _type ), 1 ) }}|No description.|
|__Self__|`undef`| asset_get_index( instanceof( self ) )|No description.|
