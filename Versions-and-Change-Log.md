# History of Component

## Which versions are stable?
Any version below **1.7.1** should be considered highly unstable. 1.7.1 is a new release, too new to be called stable, but it functions under most of our test conditions, yet we can not say it is a stable version. The only reason we are in v1's is that we released a simple version initially.

This component is being tested on both React for Web and React Native (on iOS).


***
**Note: due to the age of this component, and its ongoing testing, we do not recommend that you use it for any application that could result in financial loss or loss to persons, i.e. medical field. It is still considered unstable.**
***

## Change Log

### 1.7.1
Updated 2023-10-24

**_Changed_**
* Striped out security features as they were not working and were a mess. This has resulted in a less secure component, but one which works faster, and less inclined to have bugs.

### 1.7.0
Updated 2023-10-23

**_Changed_**
* Total redo of the code base, to deal with async calls and data drop-ins.

**_To Do_**
Cannot read properties of undefined (reading 'done') showing on some builds.

### 1.6.6
Updated Saturday 2023-10-20

**_Changed_**
* Changed the order of features that set the Secure Data Area, after a tag is closed. This was done to prevent system crashes if the variable was empty. 

**_To Do_**
* To prevent a very minor memory leak, likely to be only a few kb, remove the Security Data Area key on the deleting of the hooks.
* Before using pop features ensure the array has a value.

### 1.6.5
Updated Saturday 2023-10-20

**_To Do_**
* Fix order of Secure Data Area updating to prevent crashes

### < 1.6.5
Depreciated Code base

**_Notes_**

These versions are highly unstable. Some will cause a total system failure. Some were not liked correctly to exports. Others will cause an infinite loop on updating calls. These errors were introduced as fixes were made in a mad dash to fix the following errors that were not thought through in the first 1.0.0 release.

**_Changed_**
* Added Security Feature to help prevent data modification across components.
* Added features to prevent memory leaks on deleting components.
* Added keys to allow for many separate data areas.

### 1.0.0
Initial Release

**_Notes_**

Was a bare-bones component that at the time I thought worked. Over time and usage, new problems were found and potentially fixed.

