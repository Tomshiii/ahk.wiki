A list of Adobe function definitions, complete with examples

***

### Table of Contents:
* [After Effects](#After-Effects)
* [Premiere](#Premiere)
* [Photoshop](#Photoshop)
***

# After Effects

## `aevaluehold()`
A function to warp to one of a videos values within After Effects (`scale` , `x/y`, `rotation`, etc) and click and hold it so the user can drag to increase/decrease.

Tapping the button will reset the property.
```
aevaluehold( [button, property, optional] )
```
#### button
Type: String/variable - Hotkey

> The hotkey within after effects that's used to open up the property you wish to adjust

#### property
Type: String - Image Name

> The filename of the property itself - ie. `scale` NOT `scale.png` or `scale2`. Will require screenshots of said property in the appropriate ImageSearch folder.

#### optional
Type: Integer

> This parameter is for when you need the mouse to move extra coords over on the `x axis` to avoid the first "blue" text for some properties


The user must hover over the clip of choice before activating this function
***

## `aePreset()`
This function will drag and drop the effect of your choice onto a clip.
```
aePreset( [preset] )
```
#### preset
Type: String

> The name of your preset/effect that you wish to drag onto your clip

The user must hover over the clip of choice before activating this function
***

## `aeScaleAndPos()`
This function allows the user to quickly begin keyframing the scale & position values. Simply hover over the desired track and activate this function
***

## `motionBlur()`
This function will open up the composition settings window within After Effects, navigate its way to the "advanced" tab, find "shuttle angle" and increase it to a value of 360.
***

## `aetimeline()`
*A weaker version of `right click premiere.ahk`*

This function will gather the coordinates of the After Effects timeline and store them, then it will allow the user to move the playhead at the press of a button. Set this button to something quick to access like a mouse button (`Xbutton1/2`) or if you wish to use the keyboard, something a little more obscure like `Ctrl + Capslock`
***

# Photoshop

## `psProp()`
This function will warp the mouse to one of a photo's values (`scale`, `x/y`, `rotation`, etc), click and hold it so the user can drag to increase/decrease the value, then return once the user let's go.

Tapping the button will reset the property.
```
psProp( [image] )
```
#### image
Type: String - Image name
> This parameter is the filename of the property itself & the file extenstion - ie. `scale.png` NOT `scale`. Will require screenshots of said property in the appropriate ImageSearch folder.
***

## psSave()
This function is to speed through the twitch emote saving process within photoshop - adjusting the image size and saving all 3 sizes.
***

## psType()
This function is to quickly select a different file extension during the file saving process. When you try and save a copy of something in photoshop, it defaults to psd, this is a function to instantly pick the actual filetype you want.
```
psType( [filetype] )
```
#### filetype
Type: String - Filename
> This parameter is the filename of the filetype you wish to save as itself - ie. `png`. Will require screenshots of said filetype in the appropriate ImageSearch folder.

# Premiere