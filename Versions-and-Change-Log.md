## Stable Versions and Change Log

### Which versions are stable?
Any version below **1.6.6** should be considered unstable. 1.6.6 is the first release version, that functions under our test conditions.

This component has been tested in both React for Web and React Native (on iOS).

### Change Log

**1.6.6** - Updated Saturday 2023-10-20

_Changed_
* Changed the order of features that set the Secure Data Area, after a tag is closed. This was done to prevent system crashes if the variable was empty. 

_To Do_
* To prevent a very minor memory leak, likely to be only a few kb, remove the Security Data Area key on the deleting of the hooks.
* Before using pop features ensure the array has a value.

