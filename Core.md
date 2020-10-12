|Jump To|[`back`](https://github.com/Hyomoto/FASTv33/wiki/Manual)|
|---|---|
## Module Overview
The Core module of FAST is what all other modules build on top of.  It contains a series of low-level foundations and common functions such as data structures, a common event system, and a string parser.  The Core module contains the only object used by FAST, `__FASTtool`.  This object is not required for most features to work, and can be removed/disabled by setting `FAST_DISABLE_EVENTS` to `true`.

## Contents
* [Data Types](https://github.com/Hyomoto/FASTv33/wiki/Data-Types-Index)
* [Data Structures](https://github.com/Hyomoto/FASTv33/wiki/Data-Structures-Index)
* [Events](#events)
* [Parser](#parser)
* [Functions](#functions)
* [System](#system)

## Macros
>**__FAST_version**

Contains the current version and revision of FAST.
>**__FAST_date**

Contains the date of the last revision.
>**FAST_DISABLE_EVENTS**

Default: `true`, if set to `false`, the __FASTtool object will not be created and the event system will be disabled. \*Note: Many systems rely on the event system for some functionality, and may not work properly without it. This is largely for the benefit of Core users who do not want the __FASTtool object.
>**DEBUGGER_ENABLE**

Default: `false`, when set to `true`, this will enable debugging features in various modules, such as instantiating additional Loggers.
>**ERROR_LEVEL**

Default: 4, used by Logger to determine whether or not a log command can be ignored. When set to 4, all log commands are processed. At 3, all debug messages are suppresed. 2 will suppress notify messages as well. 1 only shows critical messages. Setting this to 0 will effectively disable the built-in log commands.
>**ERROR_CRITICAL**

Default: 1, the error level of critical messages.
>**ERROR_NONFATAL**

Default: 2, the error level of nonfatal messages.
>**ERROR_NOTIFY**

Default: 3, the error level of notify messages.
>**ERROR_DEBUG**

Default: 4, the error level of debug messages.