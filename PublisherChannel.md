|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## PublisherChannel()
*Implements:* [DsLinkedList](https://github.com/Hyomoto/FASTv33/wiki/DsLinkedList)

A simple publisher-subscriber framework. Methods are bound to the PublisherChannel, and called with the supplied parameters when a channel is notified they belong to.  These methods are called at the scope they are bound, which means they are run as if they were a part of the subscribing instance.  Thus any number of instances can subscribe to a single PublisherChannel, or even the same one multiple times if desired.
```GML

var _channel	= new PublisherChannel()

_channel.add( function( _message ) {
  show_debug_message( _message );
}
_channel.notify( "Hello World!" );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|None|||

## Methods
|Jump To|[`top`](#)|[**add**](#add-method-)|[**notify**](#notify-message-)|[**is**](#is-name-)|
|---|---|---|---|---|
> ### add( method )
*Returns:* ChainLink
|Name|Type|Purpose|
|---|---|---|
|method|`func`|The method to add to the list.|

Adds the given method to the list, and returns the link that contains it. If the provided argument is not a method, an error will be logged and the method will not be added.
***
> ### notify( message )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|message|`mixed`|The message to pass to the subscribers.|

Calls each of the subscriber methods with `message` as an argument.
***
> ### is( name )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|name|``|: "type", type : "Constructor", desc : "The Constructor to compare this against." }|

Returns `true` if the provided type is PublisherChannel.
***

## Variables
|Jump To|[`top`](#)|
|---|---|

No variables defined.
