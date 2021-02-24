# Documentation (nl_mcm)

### Author: NeverLost
### Version: 1.0.0


## Overview
### Properties
* [COMMON_STORE](#COMMON_STORE)
* [LINE_LENGTH](#LINE_LENGTH)
* [MCM_EXT](#MCM_EXT)
* [MCM_PATH_SETTINGS](#MCM_PATH_SETTINGS)

### Functions
* [AddParagraph](#AddParagraph)
* [DeleteMCMSavedPreset](#DeleteMCMSavedPreset)
* [GetMCMSavedPresets](#GetMCMSavedPresets)
* [LoadMCMFromPreset](#LoadMCMFromPreset)
* [RefreshPages](#RefreshPages)
* [SaveMCMToPreset](#SaveMCMToPreset)
* [SetMenuDialog](#SetMenuDialog)
* [SetModName](#SetModName)
* [SetSliderDialog](#SetSliderDialog)
* [SetSplashScreen](#SetSplashScreen)
* [_RegisterModule](#_RegisterModule)
* [_UnregisterModule](#_UnregisterModule)

## Properties
#### <a id="COMMON_STORE"></a> `string property COMMON_STORE`
A string common storage usable by all mod pages. \
Useful to know: The string type is able to store all other types


##### Get:
The common storage

##### Set:
store - The new string to update the common store to
***
#### <a id="LINE_LENGTH"></a> `int property LINE_LENGTH = 47 autoreadonly`
Max line length for a mcm column
***
#### <a id="MCM_EXT"></a> `string property MCM_EXT = ".nlset" autoreadonly`
Standard setting extension
***
#### <a id="MCM_PATH_SETTINGS"></a> `string property MCM_PATH_SETTINGS`
Concats the standard file path and mod name.


##### Get:
Path to local mod settings folder
***

## Functions
#### <a id="AddParagraph"></a> `function AddParagraph(string text, string begin_format = "", string end_format = "", int flags = 0x01)`
A convenience function to add a paragraph of text to the mcm page. \
Text splitting occurs when the [max line length](#LINE_LENGTH) is reached, or when a newline character (\n) is encountered.

##### Params:
* text - The text to add as a paragraph to the page
* begin_format - The format string to append at the start of each paragraph line. \
Can be used to for example add html coloring to the paragraph text
* end_format - The format string to append at the end of each paragraph line. \
Can be used to for example add html coloring to the paragraph text
* flags - The default flag of the added text options
***
#### <a id="DeleteMCMSavedPreset"></a> `int function DeleteMCMSavedPreset(string preset_name)`
Delete a given preset from the settings folder.

##### Params:
* preset_name - The preset/file name to delete

##### Return:
Error code
***
#### <a id="GetMCMSavedPresets"></a> `int function GetMCMSavedPresets(string[] presets, string default_fill, bool no_ext)`
Get an array containing the name of all saved presets.

##### Params:
* presets - An empty/none list to store the results in
* default_fill - A default string to fill the list with. Used
to create a "fake exit" button for mcm menus
* no_ext - Should the resulting list of preset names have no extension?

##### Return:
Error code
***
#### <a id="LoadMCMFromPreset"></a> `int function LoadMCMFromPreset(string preset_name, bool no_ext)`
Calls the local LoadData function on all module scripts, using the
JObjects loaded from the given file.

##### Params:
* preset_name - The preset/file name to load settings from
* no_ext - Does the supplied preset name contain a file extension?

##### Return:
Error code
***
#### <a id="RefreshPages"></a> `function RefreshPages()`
Refreshes the mod's mcm pages. \
Useful for situations where new pages/modules have been registered whilst the player is still in the mod's mcm menu. \
Thus requiring the page list to be reset. \
Use it when you need to refresh the mcm flash page list
***
#### <a id="SaveMCMToPreset"></a> `int function SaveMCMToPreset(string preset_name)`
Calls the local SaveData function on all module scripts, storing the
resulting JObjects under the given file name.

##### Params:
* preset_name - The preset/file name to store the settings under

##### Return:
Error code
***
#### <a id="SetMenuDialog"></a> `function SetMenuDialog(string[] options, int start_i, int default_i)`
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
#### <a id="SetSplashScreen"></a> `function SetSplashScreen(string path, float x, float y)`
Set a splash screen to use for the "" page of the mcm menu.

##### Params:
* path - File path of the splash screen
* x - The x position of the splash screen
* y - The y position of the splash screen
***
#### <a id="_RegisterModule"></a> `int function _RegisterModule(nl_mcm_module module, string page_name, int z)`
Internal register module function. Please opt for using the official
api in the nl_mcm_module script instead.

##### Params:
* module - Reference pointer to a module script
* page_name - The page name which the module will be stored under
* z - The Z-Index of the page. Pages are sorted in an ascending order

##### Return:
Error code
***
#### <a id="_UnregisterModule"></a> `int function _UnregisterModule(string page_name)`
Internal unregister module function. Please opt for using the official
api in the nl_mcm_module script instead.

##### Params:
* page_name - The page name of the module we want to unregister

##### Return:
Error code
***
