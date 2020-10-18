|Jump To|[`Go Back`](Core-Index)|[Arguments](#arguments)|[Methods](#methods)|[Variables](#variables)|
|---|---|---|---|---|
>## DsQueue( values... )
*Implements:* [DsChain](https://github.com/Hyomoto/FASTv33/wiki/DsChain)

A garbage-collected queue.
```GML

queue = new DsQueue()

queue.enqeue( "Hello!" )
show_debug_message( queue.dequeue() );
```
## Arguments
|Name|Type|Purpose|
|---|---|---|
|values...|`mixed`|The initial values to be pushed to the queue|

## Methods
|Jump To|[`top`](#)|[**enqueue**](#enqueue-values...-)|[**enqueue_at_head**](#enqueue_at_head-values...-)|[**dequeue**](#dequeue-values...-)|[**head**](#head-values...-)|[**tail**](#tail-values...-)|[**copy**](#copy)|[**is**](#is-type-)|
|---|---|---|---|---|---|---|---|---|
> ### enqueue( values... )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|values...|`mixed`|Enqueues the values at the tail of the queue|


***
> ### enqueue_at_head( values... )
*Returns:* N/A `undefined`
|Name|Type|Purpose|
|---|---|---|
|values...|`mixed`|Enqueues the values at the head of the queue|


***
> ### dequeue( values... )
*Returns:* Mixed
|Name|Type|Purpose|
|---|---|---|
|values...|`mixed`|Removes the value at the front of the queue and returns it|


***
> ### head( values... )
*Returns:* Mixed
|Name|Type|Purpose|
|---|---|---|
|values...|`mixed`|Returns the value at the head of the queue|


***
> ### tail( values... )
*Returns:* Mixed
|Name|Type|Purpose|
|---|---|---|
|values...|`mixed`|Removes the value at the tail of the queue and returns it|


***
> ### copy()
*Returns:* [DsQueue](https://github.com/Hyomoto/FASTv33/wiki/DsQueue)
|Name|Type|Purpose|
|---|---|---|
|None|||

Returns a copy of this DsQueue.
***
> ### is( type )
*Returns:* boolean (`true` or `false`)
|Name|Type|Purpose|
|---|---|---|
|type|``|: "Constructor", desc : "The Constructor to compare this against.", name : "type" }|

Returns `true` if the provided type is DsQueue.
***

## Variables
|Jump To|[`top`](#)|
|---|---|
* tail_link - the value at the tail_link of the queue
