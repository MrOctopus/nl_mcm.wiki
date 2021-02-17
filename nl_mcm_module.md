# Documentation (nl_mcm_module)

### Author: NeverLost
### Version: 1.0.0
This documents the new API functions in nl_mcm. \
For the original MCM Api, view [link](https://github.com/schlangster/skyui/wiki/MCM-API-Reference). \
All the original api functions are still suppoed as part of the new api.

## Overview
### Properties
* [OWNING_QUEST](#OWNING_QUEST)
* [UNSAFE_RAW_MCM](#UNSAFE_RAW_MCM)

### Functions
* [RefreshPages](#RefreshPages)
* [SetMenuDialog](#SetMenuDialog)
* [SetModName](#SetModName)
* [SetSliderDialog](#SetSliderDialog)
* [SetSplashScreen](#SetSplashScreen)

## Properties
#### <a id="OWNING_QUEST"></a> `quest property OWNING_QUEST hidden`
Grab the owning quest of the main mcm script. \
Note: This is identical to "UNSAFE_RAW_MCM as quest"


##### Get:
The nl_mcm quest
***
#### <a id="UNSAFE_RAW_MCM"></a> `nl_mcm property UNSAFE_RAW_MCM hidden`
Grab the pointer to the main mcm script. \
Note: You can speed up your script by using this, but you better know what you are doing.


##### Get:
The nl_mcm script
***

## Functions
#### <a id="RefreshPages"></a> `function RefreshPages()`
Refresh the MCM page list.
***
#### <a id="SetMenuDialog"></a> `function SetMenuDialog(string[] options, int start_i, int default_i = 0)`
A handy function to set all of the MenuDialog parameters in one go.

##### Params:
* options - A string array with all the options
* start_i - The start index
* default_i - The default index
***
#### <a id="SetModName"></a> `int function SetModName(string name)`
Set the mod page name. Can only be used before the MCM has been initialized.

##### Params:
* name - The mod's name

##### Return:
Error Code
***
#### <a id="SetSliderDialog"></a> `function SetSliderDialog(float value, float range_start, float range_end, float interval, float default)`
A handy function to set all of the SliderDialog parameters in one go.

##### Params:
* value - The current slider value
* range_start - The start range of the slider
* range_end - The end range of the slider
* interval - The interval at which the slider will increase
* default - The default value
***
#### <a id="SetSplashScreen"></a> `function SetSplashScreen(string path, float x = 0.0, float y = 0.0)`
Set the default MCM SplashScreen.

##### Params:
* path - The path to the splash image that will be displayed
* x - The x offset
* x - The y offset
***
