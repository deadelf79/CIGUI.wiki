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
Moves window to new position using speed.

__Examples:__
* `select window labeled as STR
move this window to x=200,y=300,speed=4`

_Last_ return result of window inspection (uses Kernel.inspect)

##Resize
Resize window or sprite (content over the edge cut).

__Examples:__
* `select window labeled as STR
resize this window width=300,heigth=500`

_Last_ return result of window inspection (uses Kernel.inspect)

##Set
Most usable to quickly setup set of parameters.

Difference with `move`: window or sprite transfer to new position immediately.

__Examples:__
* `last set x=100,y=200`
* `last set width=256,height=128`
* `last set back opacity=56`

_Last_ return result of window inspection (uses Kernel.inspect)