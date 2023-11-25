FastFlags are Roblox's implementation of [feature flags](https://www.optimizely.com/optimization-glossary/feature-flags/), and their intention is for Roblox to remotely alter how aspects of the game engine/client function, without needing to push out a whole new client update every time. They are essentially controlling how pre-defined sections of code in the Roblox game client function. Whether it's defining what values they work with, enabling a feature, or even skipping over them entirely, etc.

While they are always loaded online, they can be manually overriden by the user, allowing for you to similarly alter how Roblox functions. Bloxstrap features the ability to easily do this through the handy FastFlag editor.

For a list of every FastFlag that Roblox makes available, see this [scraped FastVariable list](https://github.com/MaximumADHD/Roblox-Client-Tracker/blob/roblox/FVariables.txt), or Roblox's official ClientSettings configuration list ([graphical browser](https://fflag.eryn.io)/[raw API](https://clientsettings.roblox.com/v2/settings/application/PCDesktopClient)).

It's worth mentioning that **you should only be configuring flags of which you know what they do**, and that you **have as few of them as possible**. If you don't fully understand what something does, it's possible that you may encounter problems in regards to stability, or other things that you may not be expecting.

## A further look at presets

Bloxstrap provides a number of FastFlag presets, which are simplified functions that handle the FastFlag management for you. This section provides additional information and context on what they do, and how to use them.

### Exclusive Fullscreen

Relevant flag(s): `FFlagHandleAltEnterFullscreenManually`

This preset is always enabled by default, and allows you to use exclusive fullscreen with Direct3D by pressing Alt + Enter instead of F11. Vulkan will always use exclusive fullscreen regardless. You can verify if you're in exclusive fullscreen by switching to another window on the same display with Alt + Tab. If Roblox flashes black momentarily, or un-fullscreens itself, then you were just in exclusive fullscreen.

Please note that Exclusive Fullscreen won't fully work for everyone. For instance, it may cap itself to an arbitrary framerate of its own regardless of what you have chosen, though disabling VSync in your GPU settings should fix that. For some people, the mouse cursor may not show properly. That's sort of just how it is. If you encounter that, and it noticeably impacts your gameplay, then you'll just have to not use it.

### DPI scaling fixes

Relevant flag(s): `DFFlagDisableDPIScale`

This preset fixes the problem of Roblox's rendering quality decreasing when your display scaling is greater than 100%. Here's a [before](https://github.com/pizzaboxer/bloxstrap/assets/41478239/45523483-28be-4a9d-b206-dacf824ec4a5) and [after](https://github.com/pizzaboxer/bloxstrap/assets/41478239/0acb4153-309c-483f-b940-d2f3196596f7) for comparison, at 4K with 300% scaling. If you're more focused on performance, or battery life, you might not want to enable this.

### Framerate limit

Relevant flag(s): `DFIntTaskSchedulerTargetFps`

By default, Roblox's frame rendering rate is capped to 60 FPS. This flag allows you to change that cap, with setting a high value effectively uncapping it. Note that this may cause unintended rendering/input-related side effects. If that happens, set the framerate limit as 0 to set it back to defaults, and see if anything changes.

### Escape menu version

Relevant flag(s): `FFlagDisableNewIGMinDUA`, `FFlagEnableInGameMenuControls`

Fairly self explanatory. As the 2020 menu has been abandoned for about three years, some of the buttons and controls may not work properly. Also, if you're wondering, here's what they all look like.

[![Menu](https://github.com/pizzaboxer/bloxstrap/assets/41478239/a04fe3bb-c279-4850-b60a-83da32c242d6)](https://github.com/pizzaboxer/bloxstrap/assets/41478239/a04fe3bb-c279-4850-b60a-83da32c242d6)

### GUI hiding

Relevant flag(s): `DFIntCanHideGuiGroupId`

This is a group-based FastFlag, therefore you must be in a Roblox group for it to work. It can be made to work with any group you're currently in - see the flag editor for that, but if you don't feel like doing that, and want to avoid confusion, you can just join the [Bloxstrap group](https://www.roblox.com/groups/32380007/Bloxstrap#!/about). Here are the following keyboard shortcuts it provides for toggling the visibility of GUI elements.
 
| Key combination   | Action                                                                    |
| ----------------- | ------------------------------------------------------------------------- |
| Ctrl + Shift + B  | Toggles GUIs in 3D space (BillboardGuis, SurfaceGuis, etc)                |
| Ctrl + Shift + C  | Toggles game-defined ScreenGuis                                           |
| Ctrl + Shift + G  | Toggles Roblox CoreGuis                                                   |
| Ctrl + Shift + N  | Toggles player names, and other BillboardGuis that show up above a player |

Pro tip: Ctrl + Shift + G + C + N makes for a nice screenshot :D

### Old material textures

Relevant flag(s): `FStringPartTexturePackTable2022`

Brings back the old material textures that were in use prior to 2022.

[![Materials](https://github.com/pizzaboxer/bloxstrap/assets/41478239/1a101216-1150-478c-85c8-51ad73b6d62d)](https://github.com/pizzaboxer/bloxstrap/assets/41478239/1a101216-1150-478c-85c8-51ad73b6d62d)
