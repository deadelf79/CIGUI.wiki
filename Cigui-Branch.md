#Cigui Branch
Add 'cigui' and one of command (see below) in $do to process.
##Contents:
* [start](#start)
* [finish](#finish)
* [flush](#flush)


##Start
This command evaluate when call method CIGUI.setup. In this version, do nothing serious.

Example: `cigui start`

##Finish
Disable process $do in method CIGUI.update. Need call CIGUI.setup to enable again.

Example: `cigui finish`

##Flush
Dispose all windows and sprites, created by CIGUI

Example: `cigui flush`