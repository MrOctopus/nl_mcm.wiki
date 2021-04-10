# Documentation (nl_mcm)

### Author: NeverLost
### Version: 1.0.0


## Overview
### Properties
* [LINE_LENGTH](#LINE_LENGTH)
* [MCM_PATH_SETTINGS](#MCM_PATH_SETTINGS)

### Functions
* [_RegisterModule](#_RegisterModule)
* [_UnregisterModule](#_UnregisterModule)

## Properties
#### <a id="LINE_LENGTH"></a> `int property LINE_LENGTH = 47 autoreadonly`
Max line length for a mcm column
***
#### <a id="MCM_PATH_SETTINGS"></a> `string property MCM_PATH_SETTINGS`
Concats the standard file path and mod name.


##### Get:
Path to local mod settings folder
***

## Functions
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
