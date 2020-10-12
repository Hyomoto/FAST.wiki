# Revision h

Renamed [ArrayDynamic -> ArrayList](https://github.com/Hyomoto/FASTv33/wiki/Core-(3.3)#arraylist-arraysize-default-)
* This also renames append() to add() to make it more internally consistent with other data structures.

Split [Gamepad](https://github.com/Hyomoto/FASTv33/wiki/Input-Handling-(3.3)#gamepad)
* Gamepad is now generic and contains no bound inputs, GamepadXbox and GamepadPlaystation are the pre-configured versions. There is no functionality changes here, this just simply provides a generic template that matches the controller in question.

Renamed Scripts -> Structs
* Previously all structs were in folders labeled Scripts. This was confusing, so now they are named Structs.