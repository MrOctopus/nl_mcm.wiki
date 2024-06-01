# Documentation (nl_mcm_module)

### Author: NeverLost
### Version: 1.1.4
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
* [IsMCMInitialized](#IsMCMInitialized)
* [IsMCMOpen](#IsMCMOpen)
* [IsModuleRegistered](#IsModuleRegistered)
* [PlayerUpdatedOptions](#PlayerUpdatedOptions)
* [QuickHotkey](#QuickHotkey)
* [PageName](#PageName)
* [PageOrder](#PageOrder)
* [CurrentMCMID](#CurrentMCMID)
* [CurrentFont](#CurrentFont)
* [OPTION_FLAG_NONE](#OPTION_FLAG_NONE)
* [OPTION_FLAG_DISABLED](#OPTION_FLAG_DISABLED)
* [OPTION_FLAG_HIDDEN](#OPTION_FLAG_HIDDEN)
* [OPTION_FLAG_WITH_UNMAP](#OPTION_FLAG_WITH_UNMAP)
* [LEFT_TO_RIGHT](#LEFT_TO_RIGHT)
* [TOP_TO_BOTTOM](#TOP_TO_BOTTOM)
* [CurrentVersion](#CurrentVersion)

### Events
* [OnVersionUpdate](#OnVersionUpdate)
* [OnGameReload](#OnGameReload)
* [OnConfigClose](#OnConfigClose)
* [OnPageInit](#OnPageInit)
* [OnPageDraw](#OnPageDraw)
* [OnDefaultST](#OnDefaultST)
* [OnHighlightST](#OnHighlightST)
* [OnSelectST](#OnSelectST)
* [OnSliderOpenST](#OnSliderOpenST)
* [OnMenuOpenST](#OnMenuOpenST)
* [OnColorOpenST](#OnColorOpenST)
* [OnSliderAcceptST](#OnSliderAcceptST)
* [OnMenuAcceptST](#OnMenuAcceptST)
* [OnColorAcceptST](#OnColorAcceptST)
* [OnInputOpenST](#OnInputOpenST)
* [OnInputAcceptST](#OnInputAcceptST)
* [OnKeyMapChangeST](#OnKeyMapChangeST)

### Functions
* [DEBUG_MSG](#DEBUG_MSG)
* [RegisterModule](#RegisterModule)
* [RenameModule](#RenameModule)
* [GetOtherModule](#GetOtherModule)
* [UnregisterModule](#UnregisterModule)
* [UnregisterAllModules](#UnregisterAllModules)
* [FONT_PRIMARY](#FONT_PRIMARY)
* [FONT_SECONDARY](#FONT_SECONDARY)
* [FONT_SUCCESS](#FONT_SUCCESS)
* [FONT_DANGER](#FONT_DANGER)
* [FONT_WARNING](#FONT_WARNING)
* [FONT_INFO](#FONT_INFO)
* [FONT_CUSTOM](#FONT_CUSTOM)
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
* [SetCursorFillMode](#SetCursorFillMode)
* [AddHeaderOption](#AddHeaderOption)
* [AddEmptyOption](#AddEmptyOption)
* [AddTextOptionST](#AddTextOptionST)
* [AddToggleOptionST](#AddToggleOptionST)
* [AddSliderOptionST](#AddSliderOptionST)
* [AddMenuOptionST](#AddMenuOptionST)
* [AddColorOptionST](#AddColorOptionST)
* [AddKeyMapOptionST](#AddKeyMapOptionST)
* [AddInputOptionST](#AddInputOptionST)
* [SetOptionFlagsST](#SetOptionFlagsST)
* [SetTextOptionValueST](#SetTextOptionValueST)
* [SetToggleOptionValueST](#SetToggleOptionValueST)
* [SetSliderOptionValueST](#SetSliderOptionValueST)
* [SetMenuOptionValueST](#SetMenuOptionValueST)
* [SetColorOptionValueST](#SetColorOptionValueST)
* [SetKeyMapOptionValueST](#SetKeyMapOptionValueST)
* [SetInputOptionValueST](#SetInputOptionValueST)
* [SetSliderDialogStartValue](#SetSliderDialogStartValue)
* [SetSliderDialogDefaultValue](#SetSliderDialogDefaultValue)
* [SetSliderDialogRange](#SetSliderDialogRange)
* [SetSliderDialogInterval](#SetSliderDialogInterval)
* [SetMenuDialogStartIndex](#SetMenuDialogStartIndex)
* [SetMenuDialogDefaultIndex](#SetMenuDialogDefaultIndex)
* [SetMenuDialogOptions](#SetMenuDialogOptions)
* [SetColorDialogStartColor](#SetColorDialogStartColor)
* [SetColorDialogDefaultColor](#SetColorDialogDefaultColor)
* [SetInputDialogStartText](#SetInputDialogStartText)
* [SetCursorPosition](#SetCursorPosition)
* [SetInfoText](#SetInfoText)
* [ForcePageReset](#ForcePageReset)
* [LoadCustomContent](#LoadCustomContent)
* [UnloadCustomContent](#UnloadCustomContent)
* [ShowMessage](#ShowMessage)
* [GetVersion](#GetVersion)
* [SaveData](#SaveData)
* [LoadData](#LoadData)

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
#### <a id="IsMCMInitialized"></a> `bool property IsMCMInitialized hidden`
Check if the mcm has actually finished initializing.


**Get:**
Get the initialized status of the mcm
***
#### <a id="IsMCMOpen"></a> `bool property IsMCMOpen hidden`
Check if the mcm is open and in-focus by the user.


**Get:**
Get the mcm open state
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
#### <a id="PageName"></a> `string property PageName`
Get the current page name assigned to the module.


**Get:**
Get the current page name assigned to the module

**Set:**
!!!!DO NOT SET THIS PROPERTY OUTSIDE OF THE CREATION KIT!!!!
***
#### <a id="PageOrder"></a> `int property PageOrder`
Get the current display order of the module's page name.


**Get:**
Get the current display order of the module's page name

**Set:**
!!!!DO NOT SET THIS PROPERTY OUTSIDE OF THE CREATION KIT!!!!
***
#### <a id="CurrentMCMID"></a> `int property CurrentMCMID hidden`
Useful to get the mcm's currently assigned mod id. \
Note: Don't cache this, as it might change on gamereloads.


**Get:**
Mcm id
***
#### <a id="CurrentFont"></a> `int property CurrentFont hidden`
Useful to check for the current font.


**Get:**
Get the current font
***
#### <a id="OPTION_FLAG_NONE"></a> `int property OPTION_FLAG_NONE = 0x00 autoReadonly`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).
***
#### <a id="OPTION_FLAG_DISABLED"></a> `int property OPTION_FLAG_DISABLED = 0x01 autoReadonly`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).
***
#### <a id="OPTION_FLAG_HIDDEN"></a> `int property OPTION_FLAG_HIDDEN = 0x02 autoReadonly`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).
***
#### <a id="OPTION_FLAG_WITH_UNMAP"></a> `int property OPTION_FLAG_WITH_UNMAP = 0x04 autoReadonly`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).
***
#### <a id="LEFT_TO_RIGHT"></a> `int property LEFT_TO_RIGHT = 1 autoReadonly`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).
***
#### <a id="TOP_TO_BOTTOM"></a> `int property TOP_TO_BOTTOM = 2 autoReadonly`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).
***
#### <a id="CurrentVersion"></a> `int property CurrentVersion hidden`
NL_MCM's page based version of CurrentVersion. \
See the original [SkyUI Advanced Features](https://github.com/schlangster/skyui/wiki/MCM-Advanced-Features).


**Get:**
Refer to the SkyUI API
***

## Events
#### <a id="OnVersionUpdate"></a> `event OnVersionUpdate(int new_version)`
NL_MCM's page based version of OnVersionUpdate(). \
See the original [SkyUI Advanced Features](https://github.com/schlangster/skyui/wiki/MCM-Advanced-Features).

**Flags**:

* *Marked as **override***

**Params:**
* new_version - Refer to the SkyUI API
***
#### <a id="OnGameReload"></a> `event OnGameReload()`
NL_MCM's page based version of OnGameReload. \
Does not require you to call parent.OnGameReload() as with SkyUI. \
See the original [SkyUI Advanced Features](https://github.com/schlangster/skyui/wiki/MCM-Advanced-Features).

**Flags**:

* *Marked as **override***
***
#### <a id="OnConfigClose"></a> `event OnConfigClose()`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***
***
#### <a id="OnPageInit"></a> `event OnPageInit()`
NL_MCM's page based version of OnConfigInit. \
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***
***
#### <a id="OnPageDraw"></a> `event OnPageDraw()`
NL_MCM's page based version of OnPageReset. \
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***
***
#### <a id="OnDefaultST"></a> `event OnDefaultST(string state_id)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***

**Params:**
* state_id - The nl_mcm advanced state id. Ignore this variable if you are not using advanced states
***
#### <a id="OnHighlightST"></a> `event OnHighlightST(string state_id)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***

**Params:**
* state_id - The nl_mcm advanced state id. Ignore this variable if you are not using advanced states
***
#### <a id="OnSelectST"></a> `event OnSelectST(string state_id)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***

**Params:**
* state_id - The nl_mcm advanced state id. Ignore this variable if you are not using advanced states
***
#### <a id="OnSliderOpenST"></a> `event OnSliderOpenST(string state_id)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***

**Params:**
* state_id - The nl_mcm advanced state id. Ignore this variable if you are not using advanced states
***
#### <a id="OnMenuOpenST"></a> `event OnMenuOpenST(string state_id)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***

**Params:**
* state_id - The nl_mcm advanced state id. Ignore this variable if you are not using advanced states
***
#### <a id="OnColorOpenST"></a> `event OnColorOpenST(string state_id)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***

**Params:**
* state_id - The nl_mcm advanced state id. Ignore this variable if you are not using advanced states
***
#### <a id="OnSliderAcceptST"></a> `event OnSliderAcceptST(string state_id, float f)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***

**Params:**
* state_id - The nl_mcm advanced state id. Ignore this variable if you are not using advanced states
* f - Refer to the SkyUI API
***
#### <a id="OnMenuAcceptST"></a> `event OnMenuAcceptST(string state_id, int i)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***

**Params:**
* state_id - The nl_mcm advanced state id. Ignore this variable if you are not using advanced states
* i - Refer to the SkyUI API
***
#### <a id="OnColorAcceptST"></a> `event OnColorAcceptST(string state_id, int col)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***

**Params:**
* state_id - The nl_mcm advanced state id. Ignore this variable if you are not using advanced states
* col - Refer to the SkyUI API
***
#### <a id="OnInputOpenST"></a> `event OnInputOpenST(string state_id)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***

**Params:**
* state_id - The nl_mcm advanced state id. Ignore this variable if you are not using advanced states
***
#### <a id="OnInputAcceptST"></a> `event OnInputAcceptST(string state_id, string str)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***

**Params:**
* state_id - The nl_mcm advanced state id. Ignore this variable if you are not using advanced states
* str - Refer to the SkyUI API
***
#### <a id="OnKeyMapChangeST"></a> `event OnKeyMapChangeST(string state_id, int keyCode)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Flags**:

* *Marked as **override***

**Params:**
* state_id - The nl_mcm advanced state id. Ignore this variable if you are not using advanced states
* keycode - Refer to the SkyUI API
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
#### <a id="GetOtherModule"></a> `nl_mcm_module function GetOtherModule(string page_name)`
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
#### <a id="SetCursorFillMode"></a> `function SetCursorFillMode(int a_fillMode)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_fillMode - Refer to the SkyUI API
***
#### <a id="AddHeaderOption"></a> `int function AddHeaderOption(string a_text, int a_flags = 0)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_text - Refer to the SkyUI API
* a_flags - Refer to the SkyUI API

**Return:**
Refer to the SkyUI API
***
#### <a id="AddEmptyOption"></a> `int function AddEmptyOption()`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Return:**
Refer to the SkyUI API
***
#### <a id="AddTextOptionST"></a> `function AddTextOptionST(string a_stateName, string a_text, string a_value, int a_flags = 0)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_stateName - Refer to the SkyUI API
* a_text - Refer to the SkyUI API
* a_value - Refer to the SkyUI API
* a_flags - Refer to the SkyUI API
***
#### <a id="AddToggleOptionST"></a> `function AddToggleOptionST(string a_stateName, string a_text, bool a_checked, int a_flags = 0)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_stateName - Refer to the SkyUI API
* a_text - Refer to the SkyUI API
* a_checked - Refer to the SkyUI API
* a_flags - Refer to the SkyUI API
***
#### <a id="AddSliderOptionST"></a> `function AddSliderOptionST(string a_stateName, string a_text, float a_value, string a_formatString = "{0}", int a_flags = 0)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_stateName - Refer to the SkyUI API
* a_text - Refer to the SkyUI API
* a_value - Refer to the SkyUI API
* a_formatString - Refer to the SkyUI API
* a_flags - Refer to the SkyUI API
***
#### <a id="AddMenuOptionST"></a> `function AddMenuOptionST(string a_stateName, string a_text, string a_value, int a_flags = 0)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_stateName - Refer to the SkyUI API
* a_text - Refer to the SkyUI API
* a_value - Refer to the SkyUI API
* a_flags - Refer to the SkyUI API
***
#### <a id="AddColorOptionST"></a> `function AddColorOptionST(string a_stateName, string a_text, int a_color, int a_flags = 0)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_stateName - Refer to the SkyUI API
* a_text - Refer to the SkyUI API
* a_color - Refer to the SkyUI API
* a_flags - Refer to the SkyUI API
***
#### <a id="AddKeyMapOptionST"></a> `function AddKeyMapOptionST(string a_stateName, string a_text, int a_keyCode, int a_flags = 0)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_stateName - Refer to the SkyUI API
* a_text - Refer to the SkyUI API
* a_keyCode - Refer to the SkyUI API
* a_flags - Refer to the SkyUI API
***
#### <a id="AddInputOptionST"></a> `function AddInputOptionST(string a_stateName, string a_text, string a_value, int a_flags = 0)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_stateName - Refer to the SkyUI API
* a_text - Refer to the SkyUI API
* a_value - Refer to the SkyUI API
* a_flags - Refer to the SkyUI API
***
#### <a id="SetOptionFlagsST"></a> `function SetOptionFlagsST(int a_flags, bool a_noUpdate = false, string a_stateName = "")`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_flags - Refer to the SkyUI API
* a_noUpdate - Refer to the SkyUI API
* a_stateName - Refer to the SkyUI API
***
#### <a id="SetTextOptionValueST"></a> `function SetTextOptionValueST(string a_value, bool a_noUpdate = false, string a_stateName = "")`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_value - Refer to the SkyUI API
* a_noUpdate - Refer to the SkyUI API
* a_stateName - Refer to the SkyUI API
***
#### <a id="SetToggleOptionValueST"></a> `function SetToggleOptionValueST(bool a_checked, bool a_noUpdate = false, string a_stateName = "")`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_checked - Refer to the SkyUI API
* a_noUpdate - Refer to the SkyUI API
* a_stateName - Refer to the SkyUI API
***
#### <a id="SetSliderOptionValueST"></a> `function SetSliderOptionValueST(float a_value, string a_formatString = "{0}", bool a_noUpdate = false, string a_stateName = "")`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_value - Refer to the SkyUI API
* a_formatString - Refer to the SkyUI API
* a_noUpdate - Refer to the SkyUI API
* a_stateName - Refer to the SkyUI API
***
#### <a id="SetMenuOptionValueST"></a> `function SetMenuOptionValueST(string a_value, bool a_noUpdate = false, string a_stateName = "")`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_value - Refer to the SkyUI API
* a_noUpdate - Refer to the SkyUI API
* a_stateName - Refer to the SkyUI API
***
#### <a id="SetColorOptionValueST"></a> `function SetColorOptionValueST(int a_color, bool a_noUpdate = false, string a_stateName = "")`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_color - Refer to the SkyUI API
* a_noUpdate - Refer to the SkyUI API
* a_stateName - Refer to the SkyUI API
***
#### <a id="SetKeyMapOptionValueST"></a> `function SetKeyMapOptionValueST(int a_keyCode, bool a_noUpdate = false, string a_stateName = "")`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_keyCode - Refer to the SkyUI API
* a_noUpdate - Refer to the SkyUI API
* a_stateName - Refer to the SkyUI API
***
#### <a id="SetInputOptionValueST"></a> `function SetInputOptionValueST(string a_value, bool a_noUpdate = false, string a_stateName = "")`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_value - Refer to the SkyUI API
* a_noUpdate - Refer to the SkyUI API
* a_stateName - Refer to the SkyUI API
***
#### <a id="SetSliderDialogStartValue"></a> `function SetSliderDialogStartValue(float a_value)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_value - Refer to the SkyUI API
***
#### <a id="SetSliderDialogDefaultValue"></a> `function SetSliderDialogDefaultValue(float a_value)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_value - Refer to the SkyUI API
***
#### <a id="SetSliderDialogRange"></a> `function SetSliderDialogRange(float a_minValue, float a_maxValue)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_minValue - Refer to the SkyUI API
* a_maxValue - Refer to the SkyUI API
***
#### <a id="SetSliderDialogInterval"></a> `function SetSliderDialogInterval(float a_value)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_value - Refer to the SkyUI API
***
#### <a id="SetMenuDialogStartIndex"></a> `function SetMenuDialogStartIndex(int a_value)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_value - Refer to the SkyUI API
***
#### <a id="SetMenuDialogDefaultIndex"></a> `function SetMenuDialogDefaultIndex(int a_value)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_value - Refer to the SkyUI API
***
#### <a id="SetMenuDialogOptions"></a> `function SetMenuDialogOptions(string[] a_options)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_options - Refer to the SkyUI API
***
#### <a id="SetColorDialogStartColor"></a> `function SetColorDialogStartColor(int a_color)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_color - Refer to the SkyUI API
***
#### <a id="SetColorDialogDefaultColor"></a> `function SetColorDialogDefaultColor(int a_color)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_color - Refer to the SkyUI API
***
#### <a id="SetInputDialogStartText"></a> `function SetInputDialogStartText(string a_value)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_value - Refer to the SkyUI API
***
#### <a id="SetCursorPosition"></a> `function SetCursorPosition(int a_position)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_position - Refer to the SkyUI API
***
#### <a id="SetInfoText"></a> `function SetInfoText(string a_text)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_text - Refer to the SkyUI API
***
#### <a id="ForcePageReset"></a> `function ForcePageReset()`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).
***
#### <a id="LoadCustomContent"></a> `function LoadCustomContent(string a_source, float a_x = 0.0, float a_y = 0.0)`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_source - Refer to the SkyUI API
* a_x - Refer to the SkyUI API
* a_y - Refer to the SkyUI API
***
#### <a id="UnloadCustomContent"></a> `function UnloadCustomContent()`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).
***
#### <a id="ShowMessage"></a> `bool function ShowMessage(string a_message, bool a_withCancel = true, string a_acceptLabel = "$Accept", string a_cancelLabel = "$Cancel")`
See the original [SkyUI API](https://github.com/schlangster/skyui/wiki/MCM-API-Reference).

**Params:**
* a_message - Refer to the SkyUI API
* a_withCancel - Refer to the SkyUI API
* a_acceptLabel - Refer to the SkyUI API
* a_cancelLabel - Refer to the SkyUI API

**Return:**
Refer to the SkyUI API
***
#### <a id="GetVersion"></a> `int function GetVersion()`
NL_MCM's page based version of GetVersion(). \
See the original [SkyUI Advanced Features](https://github.com/schlangster/skyui/wiki/MCM-Advanced-Features).

**Flags**:

* *Marked as **override***

**Return:**
Refer to the SkyUI API
***
#### <a id="SaveData"></a> `int function SaveData()`
Requires JContainers to function. \
Function to save the page's/module's data to a MCM preset. Use jContainers to create a object type of your choice and store the data in it.

**Flags**:

* *Marked as **override***

**Return:**
Your jContainer object id
***
#### <a id="LoadData"></a> `function LoadData(int jObj)`
Requires JContainers to function. \
Function to load the page's/module's data from a MCM preset. Use jContainers to load the object data you previously stored in SaveData().

**Flags**:

* *Marked as **override***

**Params:**
* jObj - The jContainer object id returned from loading the preset data
***
