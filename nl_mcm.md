# Documentation (nl_mcm)

### Author: NeverLost
### Version: 1.0.3
This documents the important functions in the backbone nl_mcm script. \

## Overview
### Properties
* [DEBUG_FLAG_E](#DEBUG_FLAG_E)
* [DEBUG_FLAG_N](#DEBUG_FLAG_N)
* [DEBUG_FLAG_T](#DEBUG_FLAG_T)
* [MCM_EXT](#MCM_EXT)
* [MCM_PATH_SETTINGS](#MCM_PATH_SETTINGS)

### Functions
* [DEBUG_MSG](#DEBUG_MSG)
* [_RegisterModule](#_RegisterModule)
* [_UnregisterModule](#_UnregisterModule)

## Properties
#### <a id="DEBUG_FLAG_E"></a> `int property DEBUG_FLAG_E = 0x00 autoreadonly`
 Empty debug flag 
***
#### <a id="DEBUG_FLAG_N"></a> `int property DEBUG_FLAG_N = 0x02 autoreadonly`
 Notification debug flag
***
#### <a id="DEBUG_FLAG_T"></a> `int property DEBUG_FLAG_T = 0x01 autoreadonly`
 Trace debug flag 
***
#### <a id="MCM_EXT"></a> `string property MCM_EXT = ".nlset" autoreadonly`
 Preset file extension 
***
#### <a id="MCM_PATH_SETTINGS"></a> `string property MCM_PATH_SETTINGS hidden`
Concats the standard file path and mod name.


##### Get:
Path to local mod settings folder
***

## Functions
#### <a id="DEBUG_MSG"></a> `string function DEBUG_MSG(string msg = "", int flag = 0x01)`
Debug helper function for error messages. \
Prints to a given debug channel in the format "NL_MCM(ModName, ScriptName, ModName): msg".

##### Params:
* msg - Error message
* flag - Which debug channel to use. \
Use either [Empty](#DEBUG_FLAG_E), [Trace](#DEBUG_FLAG_T), [Notifications](#DEBUG_FLAG_N), or combinations (just add the flags together) FLAG_T + FLAG_N

##### Return:
The concatted error message
***
#### <a id="_RegisterModule"></a> `int function _RegisterModule(nl_mcm_module module, string page_name, int z)`
Internal register module function. \
Please opt for using the official api in the nl_mcm_module script instead.

##### Params:
* module - Reference pointer to a module script
* page_name - The page name which the module will be stored under
* z - The Z-Index of the page. Pages are sorted in an ascending order

##### Return:
Error code
***
#### <a id="_UnregisterModule"></a> `int function _UnregisterModule(string page_name)`
Internal unregister module function. \
Please opt for using the official api in the nl_mcm_module script instead.

##### Params:
* page_name - The page name of the module we want to unregister

##### Return:
Error code
***
