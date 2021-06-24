|Jump To|[`Go Back`](Input-Handling-Index)|[Methods](#methods)|[Variables](#Variables)|
|---|---|-|-|
>## __Gamepad__(  )
*Implements:* [__Struct__](__Struct__)

No description.

## Methods
|Jump To|[`top`](#)|[**input**](#input-contant-gamepad-)|[**inputAxis**](#inputaxis-contant-gamepad-_gamepad-)|[**set_deadzone**](#set_deadzone-_amount-)|
|---|---|-|-|-|
> ### input( contant, gamepad )
|Name|Type|Purpose|
|---|---|---|
|contant|`int`|The gamepad button constant to bind.|
|gamepad|[Gamepad](gamepad)|This should generally be `self`, as the inputs much reach back to Gamepad to find the pad index.|

A wrapper GML's gamepad button inputs.
***
> ### inputAxis( contant, gamepad, _gamepad )
|Name|Type|Purpose|
|---|---|---|
|contant|`int`|The gamepad axis constant to bind.|
|gamepad|[Gamepad](gamepad)|This should generally be `self`, as the inputs much reach back to Gamepad to find the pad index.|
|_gamepad|undef|No description|

A wrapper GML's gamepad axis inputs.
***
> ### set_deadzone( _amount )
|Name|Type|Purpose|
|---|---|---|
|_amount|undef|No description|

No description.
***

## Variables
|Jump To|[`top`](#)|
|---|---|

|Name|Type|Initial|Purpose|
|---|---|---|---|
|port|`undef`| GamepadManager.get_port( self )|No description.|
|padIndex|`undef`| -1|No description.|
