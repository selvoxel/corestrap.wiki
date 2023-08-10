FastFlags are Roblox's implementation of [feature flags](https://www.optimizely.com/optimization-glossary/feature-flags/). They allow you to alter how the Roblox game client functions, based on the flags that Roblox makes available. This page serves as a brief overview on how to add your own flags, as well as detail what each flag preset does.

For a list of every FastFlag that Roblox makes available, see [this scraped FastVariable list](https://gist.github.com/pizzaboxer/a627b8e9f41353fb251a54517378d662), or Roblox's official ClientSettings configuration list ([browser](https://fflag.eryn.io)/[raw API](https://clientsettings.roblox.com/v2/settings/application/PCDesktopClient)).

Roblox loads FastFlags via JSON. For manually overriden FastFlags, they're stored in a file named ClientAppSettings.json, and Bloxstrap features a handy graphical editor in the menu to easily manage these overrides. 

**Note: do not edit ClientAppSettings.json directly while Bloxstrap is open. Use the menu's FastFlag editor instad.**

## A further look at presets

Bloxstrap provides a number of FastFlag presets, which are simplified functions that handle the FastFlag management for you. This section provides additional information and context on what they do, and how to use them.

### Exclusive Fullscreen

Relevant flag(s): `FFlagHandleAltEnterFullscreenManually`

This preset is always enabled by default, and allows you to use exclusive fullscreen with Direct3D by pressing Alt + Enter instead of F11. Vulkan will always use exclusive fullscreen regardless. You can verify if you're in exclusive fullscreen by switching to another window on the same display with Alt + Tab. If Roblox flashes black momentarily, or un-fullscreens itself, then you were just in exclusive fullscreen.

### DPI scaling fixes

Relevant flag(s): `DFFlagDisableDPIScale`

This preset fixes the problem of Roblox's rendering quality decreasing when your display scaling is greater than 100%. Here's a [before](https://github.com/pizzaboxer/bloxstrap/assets/41478239/45523483-28be-4a9d-b206-dacf824ec4a5) and [after](https://github.com/pizzaboxer/bloxstrap/assets/41478239/0acb4153-309c-483f-b940-d2f3196596f7) for comparison, at 4K with 300% scaling. If you're more focused on performance, or battery life, you might not want to enable this.

### Framerate limit

Relevant flag(s): `DFIntTaskSchedulerTargetFps`

By default, Roblox's frame rendering rate is capped to 60 FPS. This flag allows you to change that cap, with setting a high value effectively uncapping it. Note that this may cause unintended rendering/input-related side effects. If that happens, set the framerate limit as 0 to set it back to defaults, and see if anything changes.

### Escape menu version

Relevant flag(s): `FFlagDisableNewIGMinDUA`, `FFlagEnableInGameMenuControls`

Fairly self explanatory. As the 2020 menu has been abandoned for about three years, some of the buttons and controls may not work properly. Also, if you're wondering, here's what they all look like.

**Note:** see [this guide](https://github.com/pizzaboxer/bloxstrap/wiki/Selected-escape-menu-version-does-not-work) if your selected version is not applying.

[![Menu](https://github.com/pizzaboxer/bloxstrap/assets/41478239/a04fe3bb-c279-4850-b60a-83da32c242d6)](https://github.com/pizzaboxer/bloxstrap/assets/41478239/a04fe3bb-c279-4850-b60a-83da32c242d6)

### GUI hiding

Relevant flag(s): `DFIntCanHideGuiGroupId`

This is a group-based FastFlag, therefore you must be in a Roblox group for it to work. It can be made to work with any group you're currently in, but the easiest way to make it work is to just join the [Bloxstrap group](https://www.roblox.com/groups/32380007/Bloxstrap#!/about). Here are the following keyboard shortcuts it provides for toggling the visibility of GUI elements.

| Key combination   | Action                                                     |
| ----------------- | ---------------------------------------------------------- |
| Ctrl + Shift + B  | Toggles GUIs in 3D space (BillboardGuis, SurfaceGuis, etc) |
| Ctrl + Shift + C  | Toggles game-defined ScreenGuis                            |
| Ctrl + Shift + G  | Toggles Roblox CoreGuis                                    |
| Ctrl + Shift + N  | Toggles GUIs that are parented to a player's character     |

### Old material textures

Relevant flag(s): `FStringPartTexturePackTable2022`

Brings back the old material textures that were in use prior to 2022.

[![Materials](https://github.com/pizzaboxer/bloxstrap/assets/41478239/1a101216-1150-478c-85c8-51ad73b6d62d)](https://github.com/pizzaboxer/bloxstrap/assets/41478239/1a101216-1150-478c-85c8-51ad73b6d62d)
