# Documentation (ski_configbase)


## Overview
### Functions
* [ForcePageReset](#ForcePageReset)
* [GetCustomControl](#GetCustomControl)
* [GetVersion](#GetVersion)
* [OnColorAcceptST](#OnColorAcceptST)
* [OnColorOpenST](#OnColorOpenST)
* [OnConfigClose](#OnConfigClose)
* [OnConfigInit](#OnConfigInit)
* [OnConfigOpen](#OnConfigOpen)
* [OnConfigRegister](#OnConfigRegister)
* [OnDefaultST](#OnDefaultST)
* [OnHighlightST](#OnHighlightST)
* [OnInputAcceptST](#OnInputAcceptST)
* [OnInputOpenST](#OnInputOpenST)
* [OnKeyMapChangeST](#OnKeyMapChangeST)
* [OnMenuAcceptST](#OnMenuAcceptST)
* [OnMenuOpenST](#OnMenuOpenST)
* [OnOptionColorAccept](#OnOptionColorAccept)
* [OnOptionColorOpen](#OnOptionColorOpen)
* [OnOptionDefault](#OnOptionDefault)
* [OnOptionHighlight](#OnOptionHighlight)
* [OnOptionInputAccept](#OnOptionInputAccept)
* [OnOptionInputOpen](#OnOptionInputOpen)
* [OnOptionKeyMapChange](#OnOptionKeyMapChange)
* [OnOptionMenuAccept](#OnOptionMenuAccept)
* [OnOptionMenuOpen](#OnOptionMenuOpen)
* [OnOptionSelect](#OnOptionSelect)
* [OnOptionSliderAccept](#OnOptionSliderAccept)
* [OnOptionSliderOpen](#OnOptionSliderOpen)
* [OnPageReset](#OnPageReset)
* [OnSelectST](#OnSelectST)
* [OnSliderAcceptST](#OnSliderAcceptST)
* [OnSliderOpenST](#OnSliderOpenST)
* [OnVersionUpdate](#OnVersionUpdate)

## Functions
#### <a id="ForcePageReset"></a> `function ForcePageReset()`
Forces a full reset of the current page
***
#### <a id="GetCustomControl"></a> `String function GetCustomControl(Int a_keyCode)`
Returns the name of a custom control mapped to given keyCode, or "" if the key is not in use by this config
***
#### <a id="GetVersion"></a> `Int function GetVersion()`
Returns version of this script
***
#### <a id="OnColorAcceptST"></a> `function OnColorAcceptST(Int a_color)`
Called when a new color has been accepted for this state option
***
#### <a id="OnColorOpenST"></a> `function OnColorOpenST()`
Called when a color state option has been selected
***
#### <a id="OnConfigClose"></a> `function OnConfigClose()`
Called when this config menu is closed
***
#### <a id="OnConfigInit"></a> `function OnConfigInit()`
Called when this config menu is initialized
***
#### <a id="OnConfigOpen"></a> `function OnConfigOpen()`
Called when this config menu is opened
***
#### <a id="OnConfigRegister"></a> `function OnConfigRegister()`
Called when this config menu registered at the control panel
***
#### <a id="OnDefaultST"></a> `function OnDefaultST()`
Called when resetting a state option to its default value
***
#### <a id="OnHighlightST"></a> `function OnHighlightST()`
Called when highlighting a state option
***
#### <a id="OnInputAcceptST"></a> `function OnInputAcceptST(String a_input)`
Called when a new text input has been accepted for this state option
***
#### <a id="OnInputOpenST"></a> `function OnInputOpenST()`
Called when a text input state option has been selected
***
#### <a id="OnKeyMapChangeST"></a> `function OnKeyMapChangeST(Int a_keyCode, String a_conflictControl, String a_conflictName)`
Called when a key has been remapped for this state option
***
#### <a id="OnMenuAcceptST"></a> `function OnMenuAcceptST(Int a_index)`
Called when a menu entry has been accepted for this state option
***
#### <a id="OnMenuOpenST"></a> `function OnMenuOpenST()`
Called when a menu state option has been selected
***
#### <a id="OnOptionColorAccept"></a> `function OnOptionColorAccept(Int a_option, Int a_color)`
Called when a new color has been accepted
***
#### <a id="OnOptionColorOpen"></a> `function OnOptionColorOpen(Int a_option)`
Called when a color option has been selected
***
#### <a id="OnOptionDefault"></a> `function OnOptionDefault(Int a_option)`
Called when resetting an option to its default value
***
#### <a id="OnOptionHighlight"></a> `function OnOptionHighlight(Int a_option)`
Called when highlighting an option
***
#### <a id="OnOptionInputAccept"></a> `function OnOptionInputAccept(Int a_option, String a_input)`
Called when a new text input has been accepted
***
#### <a id="OnOptionInputOpen"></a> `function OnOptionInputOpen(Int a_option)`
Called when a text input option has been selected
***
#### <a id="OnOptionKeyMapChange"></a> `function OnOptionKeyMapChange(Int a_option, Int a_keyCode, String a_conflictControl, String a_conflictName)`
Called when a key has been remapped
***
#### <a id="OnOptionMenuAccept"></a> `function OnOptionMenuAccept(Int a_option, Int a_index)`
Called when a menu entry has been accepted
***
#### <a id="OnOptionMenuOpen"></a> `function OnOptionMenuOpen(Int a_option)`
Called when a menu option has been selected
***
#### <a id="OnOptionSelect"></a> `function OnOptionSelect(Int a_option)`
Called when a non-interactive option has been selected
***
#### <a id="OnOptionSliderAccept"></a> `function OnOptionSliderAccept(Int a_option, Float a_value)`
Called when a new slider value has been accepted
***
#### <a id="OnOptionSliderOpen"></a> `function OnOptionSliderOpen(Int a_option)`
Called when a slider option has been selected
***
#### <a id="OnPageReset"></a> `function OnPageReset(String a_page)`
Called when a new page is selected, including the initial empty page
***
#### <a id="OnSelectST"></a> `function OnSelectST()`
Called when a non-interactive state option has been selected
***
#### <a id="OnSliderAcceptST"></a> `function OnSliderAcceptST(Float a_value)`
Called when a new slider state value has been accepted
***
#### <a id="OnSliderOpenST"></a> `function OnSliderOpenST()`
Called when a slider state option has been selected
***
#### <a id="OnVersionUpdate"></a> `function OnVersionUpdate(Int a_version)`
Called when a version update of this script has been detected
***
