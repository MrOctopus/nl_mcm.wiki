# Documentation (nl_mcm_module)

### Author: NeverLost
### Version: 1.0.0
This documents the new API functions in nl_mcm. \
For the original MCM Api, view [link](https://github.com/schlangster/skyui/wiki/MCM-API-Reference). \
Only the original STATE api functions are still supported as part of the new api.

## Overview
### Properties
* [OWNING_QUEST](#OWNING_QUEST)
* [UNSAFE_RAW_MCM](#UNSAFE_RAW_MCM)

### Functions
* [AddParagraph](#AddParagraph)
* [GetCommonStore](#GetCommonStore)
* [RefreshPages](#RefreshPages)
* [SetCommonStore](#SetCommonStore)
* [SetMenuDialog](#SetMenuDialog)
* [SetModName](#SetModName)
* [SetSliderDialog](#SetSliderDialog)
* [SetSplashScreen](#SetSplashScreen)

## Properties
#### <a id="OWNING_QUEST"></a> `quest property OWNING_QUEST`
Grab the owning quest of the main mcm script. \
This is identical to casting "UNSAFE_RAW_MCM as quest".


##### Get:
The nl_mcm quest
***
#### <a id="UNSAFE_RAW_MCM"></a> `nl_mcm property UNSAFE_RAW_MCM`
Grab the pointer to the main mcm script. \
Note: You can speed up your script by using this, but you better know what you are doing.


##### Get:
The nl_mcm script
***

## Functions
#### <a id="AddParagraph"></a> `function AddParagraph(string text, string begin_format = "", string end_format = "", int flags = 0x01)`
A convenience function to add a paragraph of text to the mcm page. \
Text splitting occurs when the [max line length](#LINE_LENGTH) is reached,or when a newline character (\n) is encountered.

##### Params:
* text - The text to add as a paragraph to the page
* begin_format - The format string to append at the start of each paragraph line. \
Can be used to for example add html coloring to the paragraph text
* end_format - The format string to append at the end of each paragraph line. \
Can be used to for example add html coloring to the paragraph text
* flags - The default flag of the added text options
***
#### <a id="GetCommonStore"></a> `string function GetCommonStore(bool lock)`
Get the shared common store string. \
NOTE: Always lock the storage if you are planning on using SetCommonStore afterwards.

##### Params:
* lock - If the shared common store should lock changes from other pages
***
#### <a id="RefreshPages"></a> `function RefreshPages()`
Refreshes the mod's mcm pages. \
Useful for situations where new pages/modules have been registered whilst the player is still in the mod's mcm menu. \
Thus requiring the page list to be reset. \
Use it when you need to refresh the mcm flash page list
***
#### <a id="SetCommonStore"></a> `function SetCommonStore(string new_value)`
Set the shared common store string. \
NOTE: This will always unlock the common store

##### Params:
* new_value - The new string
***
#### <a id="SetMenuDialog"></a> `function SetMenuDialog(string[] options, int start_i, int default_i = 0)`
A convenience function to set all of the menu data using only 1 function.

##### Params:
* options - The array containig the options for the menu
* start_i - The start selection/index of the menu
* default_i - The default selection/index for the menu
***
#### <a id="SetModName"></a> `int function SetModName(string name)`
Set the mod page name. Can only be used before the MCM has been initialized.

##### Params:
* name - The mod's name

##### Return:
Error Code
***
#### <a id="SetSliderDialog"></a> `function SetSliderDialog(float value, float range_start, float range_end, float interval, float default)`
A convenience function to set all of the slider data using only 1 function.

##### Params:
* value - The value the slider is set at
* range_start - The start value of the slider
* range_end - The end value of the slider
* interval - The interval at which increments/decrements are done to the value
* default - The default value of the slider
***
#### <a id="SetSplashScreen"></a> `function SetSplashScreen(string path, float x = 0.0, float y = 0.0)`
Set a splash screen to use for the "" page of the mcm menu.

##### Params:
* path - File path of the splash screen
* x - The x position of the splash screen
* y - The y position of the splash screen
***
