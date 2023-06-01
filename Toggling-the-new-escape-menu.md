You've probably seen that Roblox is rolling out a new version of the in-game escape menu. This time, it's version 4. This page is if you're looking to enable it or disable it, since I won't be out with another Bloxstrap update for a while. Don't worry though, it's fairly straightforward.

One thing I should note is that the new V4 menu overrides all of the older menus. So, if the V4 menu shows up for you, you won't be able to use Bloxstrap's selection of older menus until you first disable it.

To toggle the escape menu, you'll have to manually edit some FastFlags by editing ClientAppSettings.json. There's a big button to let you easily access it in the Bloxstrap menu.

Be sure to follow proper JSON syntax otherwise your changes won't save. All entries must be inside the curly braces, and every entry except for the last must have a comma at the end.

### Force enabling the menu
```json
"FFlagEnableInGameMenuControls": "True"
```

### Force disabling the menu
```json
"FFlagEnableInGameMenuControls": "False",
"FFlagEnableV3MenuABTest3": "False",
"FFlagEnableMenuControlsABTest": "False"
```