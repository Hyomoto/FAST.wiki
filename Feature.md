|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## Feature( name, version, date, struct )
*Implements:* None

The Feature constructor is an interface for creating instantiate-on-demand constructors that plug into the FAST framework. Most modules use it to declare themselves as well as create themselves a Logger and any other library functions associated with it. This allows reducing namespace clutter, as well as providing a private-like wrapper for your constructor method. The general format for creating a feature is:
```GML

function MyFeature() {
  static feature	= function() constructor {
    static log	= function( _value ) {
      static logger	= new Logger( "myfeature", 144, System );
      logger.write( _value );
    }
	}
  static instance = new Feature( "MyFeature", "1.0", "10/10/1010", new feature() );
  return instance.struct;
}
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|name|`string`|The name of the feature being created.|
|version|`string`|The version of the feature being created.|
|date|`string`|The date the feature was created.|
|struct|`struct`|A structure of data that will be returned.|

## Methods
|Jump To|[`top`](#)|[**toString**](#toString)|
|---|---|---|
> ### toString()
*Returns:* string (`"string"`)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns the structure as a string.
***

## Variables
|Jump To|[`top`](#)|
|---|---|
* name - The name of the feature.
* version - The version of the feature.
* date - The date of the feature.
* struct - The struct provided, and what should be returned by the feature wrapper function.
