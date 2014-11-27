Add 'window' and one of command (see below) in $do to process.

##Contents:
* [create](#create)

##Create
Creates new window and adds it in internal array.

__Examples:__
* `create window`
* `create window at x=INT,y=INT`
* `create window with width=INT, height=INT`

_Last_ return result of window inspection (uses Kernel.inspect)

##Dispose
Disposes selected window (use _last_ for last used window
 or _select_ to select window from internal array).
 
__Examples:__
* `dispose window index=INT`
* `dispose window label=STR`
* `dispose last`
* `select window index INT
dispose this`

_Last_ return `CIGUI disposed window`

##Move
Moves window to new position.

__Examples:__
* `select window labeled as STR
move this to x=200,y=300,speed=4`

_Last_ return result of window inspection (uses Kernel.inspect)

##Set
Most usable to quickly set parameters.

__Examples:__
* `last set x=100`
* `last set y=200`
* `last set back opacity=56`