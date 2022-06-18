# Documentation (nl_mcm_module)

### Author: NeverLost
### Version: 1.1.0
This documents the new API functions in nl_mcm. \
For the original mcm Api, see [link](https://github.com/schlangster/skyui/wiki/MCM-API-Reference). \
Only STATE api functions are supported as part of the new api.

## Overview
### Properties
* [DEBUG_FLAG_E](#DEBUG_FLAG_E)
* [DEBUG_FLAG_T](#DEBUG_FLAG_T)
* [DEBUG_FLAG_N](#DEBUG_FLAG_N)
* [OK](#OK)
* [ERROR](#ERROR)
* [ERROR_MODULE_FULL](#ERROR_MODULE_FULL)
* [ERROR_MODULE_TAKEN](#ERROR_MODULE_TAKEN)
* [ERROR_MODULE_INIT](#ERROR_MODULE_INIT)
* [ERROR_MODULE_NONE](#ERROR_MODULE_NONE)
* [ERROR_MCM_NONEQUEST](#ERROR_MCM_NONEQUEST)
* [ERROR_MCM_NONE](#ERROR_MCM_NONE)
* [FONT_TYPE_DEFAULT](#FONT_TYPE_DEFAULT)
* [FONT_TYPE_PAPER](#FONT_TYPE_PAPER)
* [UNSAFE_RAW_MCM](#UNSAFE_RAW_MCM)
* [IsModuleRegistered](#IsModuleRegistered)
* [PlayerUpdatedOptions](#PlayerUpdatedOptions)
* [QuickHotkey](#QuickHotkey)

### Functions
* [DEBUG_MSG](#DEBUG_MSG)
* [RegisterModule](#RegisterModule)
* [RenameModule](#RenameModule)
* [GetModule](#GetModule)
* [UnregisterModule](#UnregisterModule)
* [UnregisterAllModules](#UnregisterAllModules)
* [FONT_PRIMARY](#FONT_PRIMARY)
* [FONT_SECONDARY](#FONT_SECONDARY)
* [FONT_SUCCESS](#FONT_SUCCESS)
* [FONT_DANGER](#FONT_DANGER)
* [FONT_WARNING](#FONT_WARNING)
* [FONT_INFO](#FONT_INFO)
* [FONT_CUSTOM](#FONT_CUSTOM)
* [GetCurrentFont](#GetCurrentFont)
* [GetMCMID](#GetMCMID)
* [GetCommonStore](#GetCommonStore)
* [SetCommonStore](#SetCommonStore)
* [SetModName](#SetModName)
* [SetLandingPage](#SetLandingPage)
* [SetSplashScreen](#SetSplashScreen)
* [SetFont](#SetFont)
* [SetPersistentMCMPreset](#SetPersistentMCMPreset)
* [AddParagraph](#AddParagraph)
* [SetSliderDialog](#SetSliderDialog)
* [SetMenuDialog](#SetMenuDialog)
* [ForcePageListReset](#ForcePageListReset)
* [GoToPage](#GoToPage)
* [OpenMCM](#OpenMCM)
* [CloseMCM](#CloseMCM)
* [GetFullMCMPresetPath](#GetFullMCMPresetPath)
* [SaveMCMToPreset](#SaveMCMToPreset)
* [LoadMCMFromPreset](#LoadMCMFromPreset)
* [GetNumMCMSavedPresets](#GetNumMCMSavedPresets)
* [GetMCMSavedPresets](#GetMCMSavedPresets)
* [DeleteMCMSavedPreset](#DeleteMCMSavedPreset)

## Properties
#### <a id="DEBUG_FLAG_E"></a> `int property DEBUG_FLAG_E = 0x00 autoreadonly`
 Empty debug flag 
***
#### <a id="DEBUG_FLAG_T"></a> `int property DEBUG_FLAG_T = 0x01 autoreadonly`
 Trace debug flag 
***
#### <a id="DEBUG_FLAG_N"></a> `int property DEBUG_FLAG_N = 0x02 autoreadonly`
 Notification debug flag
***
#### <a id="OK"></a> `int property OK = 1 autoreadonly`
 Error return code for general success 
***
#### <a id="ERROR"></a> `int property ERROR = 0 autoreadonly`
 Error return code for general errors 
***
#### <a id="ERROR_MODULE_FULL"></a> `int property ERROR_MODULE_FULL = -1 autoreadonly`
 Error return code for max module/page limit being reached 
***
#### <a id="ERROR_MODULE_TAKEN"></a> `int property ERROR_MODULE_TAKEN = -2 autoreadonly`
 Error return code for module/page name being taken 
***
#### <a id="ERROR_MODULE_INIT"></a> `int property ERROR_MODULE_INIT = -3 autoreadonly`
 Error return code for the mcm not being initialized 
***
#### <a id="ERROR_MODULE_NONE"></a> `int property ERROR_MODULE_NONE = -4 autoreadonly`
 Error return code for the mcm not containing the given module/page name 
***
#### <a id="ERROR_MCM_NONEQUEST"></a> `int property ERROR_MCM_NONEQUEST = -10 autoreadonly`
 Error return code for the mcm quest editorid not being found 
***
#### <a id="ERROR_MCM_NONE"></a> `int property ERROR_MCM_NONE = -20 autoreadonly`
 Error return code for the mcm quest not having a nl_mcm script attached 
***
#### <a id="FONT_TYPE_DEFAULT"></a> `int property FONT_TYPE_DEFAULT = 0x00 autoreadonly`
 Default type font 
***
#### <a id="FONT_TYPE_PAPER"></a> `int property FONT_TYPE_PAPER = 0x01 autoreadonly`
 Paper type font 
***
#### <a id="UNSAFE_RAW_MCM"></a> `nl_mcm property UNSAFE_RAW_MCM hidden`
Grab the pointer to the main mcm script. \
Note: You can speed up your script by using this, but you better know what you are doing.


**Get:**
The nl_mcm script
***
#### <a id="IsModuleRegistered"></a> `bool property IsModuleRegistered hidden`
Check if the module is registered to a mcm.


**Get:**
Get the module's state
***
#### <a id="PlayerUpdatedOptions"></a> `bool property PlayerUpdatedOptions hidden`
Check if the user has changed any of the mcm options.


**Get:**
Get the update state for the current session
***
#### <a id="QuickHotkey"></a> `int property QuickHotkey hidden`
If this hotkey is set, it allows the user to immediately open or close the mcm menu \
by pressing the defined hotkey.


**Get:**
Get the current quickhotkey for the mcm

**Set:**
Set the new quickhotkey for the mcm
***

## Functions
#### <a id="DEBUG_MSG"></a> `string function DEBUG_MSG(string msg = "", int flag = 0x01)`
Debug helper function for error messages. \
Prints to a given debug channel in the format "NL_MCM(ModName, ScriptName, PageName): msg".

**Params:**
* msg - Error message
* flag - Which debug channel to use. \
Use either [Empty](#DEBUG_FLAG_E), [Trace](#DEBUG_FLAG_T), [Notifications](#DEBUG_FLAG_N), or combinations (just add the flags together) FLAG_T + FLAG_N

**Return:**
The concatted error message
***
#### <a id="RegisterModule"></a> `int function RegisterModule(string page_name, int z = 0, string quest_editorid = "")`
Register the module/page to a mcm.

**Params:**
* page_name - The page name to display in the mcm
* z - The z index of the module/page in the mcm page list. Lower values will appear first
* quest_editorid - The editor id of the quest containing the nl_mcm script. Defaults to the same quest as the module is attached to

**Return:**
The error code
***
#### <a id="RenameModule"></a> `int function RenameModule(string page_name)`
Rename the module's page name in the attached mcm.

**Params:**
* page_name - The new page name

**Return:**
The error code
***
#### <a id="GetModule"></a> `nl_mcm_module function GetModule(string page_name)`
Get another module/page from the attached mcm.

**Return:**
The nl_mcm_module script. Remember to cast this value to your own extending script type
***
#### <a id="UnregisterModule"></a> `int function UnregisterModule()`
Unregister the module/page from the attached mcm.

**Return:**
The error code
***
#### <a id="UnregisterAllModules"></a> `int function UnregisterAllModules()`
Unregister all modules/pages from the attached mcm.

**Return:**
The error code
***
#### <a id="FONT_PRIMARY"></a> `string function FONT_PRIMARY(string text = "")`
Wraps a string in the FONT_PRIMARY type formatting. \
Switches automatically depending on the installed UI skin.

**Params:**
* text - The string to wrap in color
***
#### <a id="FONT_SECONDARY"></a> `string function FONT_SECONDARY(string text = "")`
Wraps a string in the FONT_SECONDARY type formatting. \
Switches automatically depending on the installed UI skin.

**Params:**
* text - The string to wrap in color
***
#### <a id="FONT_SUCCESS"></a> `string function FONT_SUCCESS(string text = "")`
Wraps a string in the FONT_SUCCESS type formatting. \
Switches automatically depending on the installed UI skin.

**Params:**
* text - The string to wrap in color
***
#### <a id="FONT_DANGER"></a> `string function FONT_DANGER(string text = "")`
Wraps a string in the FONT_DANGER type formatting. \
Switches automatically depending on the installed UI skin.

**Params:**
* text - The string to wrap in color
***
#### <a id="FONT_WARNING"></a> `string function FONT_WARNING(string text = "")`
Wraps a string in the FONT_WARNING type formatting. \
Switches automatically depending on the installed UI skin.

**Params:**
* text - The string to wrap in color
***
#### <a id="FONT_INFO"></a> `string function FONT_INFO(string text = "")`
Wraps a string in the FONT_INFO type formatting. \
Switches automatically depending on the installed UI skin.

**Params:**
* text - The string to wrap in color
***
#### <a id="FONT_CUSTOM"></a> `string function FONT_CUSTOM(string text = "", string color)`
Wraps a string in a custom font type formatting. \
Does not switch automatically depending on the installed UI skin.

**Params:**
* text - The string to wrap in color
* color - The color code, RGB format (#FFFFFF)
***
#### <a id="GetCurrentFont"></a> `int function GetCurrentFont()`
Getter for the current font.

**Return:**
Current font
***
#### <a id="GetMCMID"></a> `int function GetMCMID()`
Getter for the mcm's mod id. \
Note: Don't cache this, as it might change on gamereloads.

**Return:**
Mcm id
***
#### <a id="GetCommonStore"></a> `string function GetCommonStore(bool lock)`
Get the shared common store string. \
NOTE: Always lock the storage if you are planning on using SetCommonStore afterwards.

**Params:**
* lock - If the shared common store should lock changes from other pages

**Return:**
The common store string
***
#### <a id="SetCommonStore"></a> `function SetCommonStore(string new_value)`
Set the shared common store string. \
NOTE: This will always unlock the common store

**Params:**
* new_value - The new string
***
#### <a id="SetModName"></a> `function SetModName(string name)`
Set the mod page name. Can only be used before the mcm has been initialized.

**Params:**
* name - The mod's name
***
#### <a id="SetLandingPage"></a> `function SetLandingPage(string page_name)`
Set the mcm landing page.

**Params:**
* page_name - The landing page's name
***
#### <a id="SetSplashScreen"></a> `function SetSplashScreen(string path, float x = 0.0, float y = 0.0)`
Set a splash screen to use for the "" page of the mcm menu.

**Params:**
* path - File path of the splash screen
* x - The x position of the splash screen
* y - The y position of the splash screen
***
#### <a id="SetFont"></a> `function SetFont(int font = 0x00)`
Set font type. \
See: [Default Color](#FONT_TYPE_DEFAULT) and [Paper Color](#FONT_TYPE_PAPER).

**Params:**
* font - The new font type
***
#### <a id="SetPersistentMCMPreset"></a> `function SetPersistentMCMPreset(string preset_path)`
Set the preset file path that will be used to persist user settings across save games.

**Params:**
* preset_path - The path to the preset to save and load settings to/from
***
#### <a id="AddParagraph"></a> `function AddParagraph(string text, string format = "", int flags = 0x01)`
A convenience function to add a paragraph of text to the mcm page. \
Text splitting occurs when the max line length is reached,or when a newline character (\n) is encountered. \
NOTE: You need to use the format parameter for fonts

**Params:**
* text - The text to add as a paragraph to the page
* format - The format/font to wrap the text in.
* flags - The default flag of the added text options
***
#### <a id="SetSliderDialog"></a> `function SetSliderDialog(float value, float range_start, float range_end, float interval, float default = 0.0)`
A convenience function to set all of the slider data using only 1 function.

**Params:**
* value - The value the slider is set at
* range_start - The start value of the slider
* range_end - The end value of the slider
* interval - The interval at which increments/decrements are done to the value
* default - The default value of the slider
***
#### <a id="SetMenuDialog"></a> `function SetMenuDialog(string[] options, int start_i, int default_i = 0)`
A convenience function to set all of the menu data using only 1 function.

**Params:**
* options - The array containig the options for the menu
* start_i - The start selection/index of the menu
* default_i - The default selection/index for the menu
***
#### <a id="ForcePageListReset"></a> `function ForcePageListReset(bool stay = true)`
Refreshes the mod's mcm page list. \
Useful for situations where new pages/modules have been registered whilst the player is still in the mod's mcm menu, \
which will require the page list to be refreshed.

**Params:**
* stay - Should the user stay on the page
***
#### <a id="GoToPage"></a> `function GoToPage(string page_name)`
Go to a given mcm page.

**Params:**
* page_name - The page to go to
***
#### <a id="OpenMCM"></a> `function OpenMCM(string landing_page_name = "")`
Open the attached mcm.

**Params:**
* landing_page_name - If set to a valid page name, it will open the mcm at this page
***
#### <a id="CloseMCM"></a> `function CloseMCM(bool close_journal = false)`
Close the attached mcm.

**Params:**
* close_journal - If set to true, it will close the quest journal too
***
#### <a id="GetFullMCMPresetPath"></a> `string function GetFullMCMPresetPath(string preset_path)`
Gets the full path for a given preset_path

**Params:**
* preset_path - The local path to the stored preset

**Return:**
The full preset path
***
#### <a id="SaveMCMToPreset"></a> `function SaveMCMToPreset(string preset_path)`
Calls the local SaveData function on all module scripts, storing the resulting JObjects under the given file name.

**Params:**
* preset_path - The path to the preset to store the settings under
***
#### <a id="LoadMCMFromPreset"></a> `function LoadMCMFromPreset(string preset_path)`
Calls the local LoadData function on all module scripts, using the JObjects loaded from the given file.

**Params:**
* preset_path - The path to the preset to load settings from
***
#### <a id="GetNumMCMSavedPresets"></a> `int function GetNumMCMSavedPresets(string dir_path = "")`
Get the number of saved presets.

**Params:**
* dir_path - The directory path of the presets. Defaults to current mcm menu directory

**Return:**
Number of saved presets at given path
***
#### <a id="GetMCMSavedPresets"></a> `string[] function GetMCMSavedPresets(string default, string dir_path = "")`
Get an array containing the name of all saved presets.

**Params:**
* default - A default string to fill the list with. Used to create a "fake exit" button for mcm menus
* dir_path - The directory path of the presets. Defaults to current mcm menu directory

**Return:**
Saved preset names at given path
***
#### <a id="DeleteMCMSavedPreset"></a> `function DeleteMCMSavedPreset(string preset_path)`
Delete a given preset from the settings folder.

**Params:**
* preset_path - The path to the preset to delete
***
