Add 'cigui' and one of command (see below) in $do to process.
##Contents:
* [start](#start)
* [finish](#finish)
* [flush](#flush)


##Start
This command evaluate when call method CIGUI.setup. In this version, do nothing serious.

Example: `cigui start`

_Last_ return `CIGUI started`

##Finish
Disable process $do in method CIGUI.update. Need call CIGUI.setup to enable again.

Call `CantInterpretCommand` exception if $do is not empty when CIGUI.update starts.

Example: `cigui finish`

_Last_ return `CIGUI finished`

##Flush
Dispose all windows and sprites, created by CIGUI

Example: `cigui flush`

_Last_ return `CIGUI cleared`