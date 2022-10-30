A list of function definitions, complete with examples

***

### Table of Contents:

* NLE functions
  * Adobe
    * [After Effects](#After-Effects)
    * [Premiere](#Premiere)
    * [Photoshop](#Photoshop)
  * Davinci
    * [Resolve](#Resolve)
* [General](#General)
* [Startup](#Startup)
* [switchTo](#switchTo)
* [Windows](#Windows)

***

# After Effects

## `aevaluehold()`
A function to warp to one of a videos values within After Effects (`scale` , `x/y`, `rotation`, etc) and click and hold it so the user can drag to increase/decrease. Also allows for tap to reset.

```
aevaluehold( [button, property, optional] )
```
#### button
> Type: String - Hotkey

The hotkey within after effects that's used to open up the property you wish to adjust

#### property
> Type: String - Image Name

The filename of the property itself - ie. `scale` NOT `scale.png` or `scale2`. Will require screenshots of said property in the appropriate ImageSearch folder.

#### optional
> Type: Integer

This parameter is for when you need the mouse to move extra coords over on the `x axis` to avoid the first "blue" text for some properties

***

## `aePreset()`



# General

# Photoshop

# Premiere

# Resolve

# Startup

# switchTo

# Windows