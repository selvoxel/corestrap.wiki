## Keyboard controls

| Action          | Keyboard Shortcut | Comments                                                                                 |
| --------------- | ----------------- | ---------------------------------------------------------------------------------------- |
| Toggle Menu     | Shift + Tab       |                                                                                          |
| Toggle Effects  | Shift + F6        | A preset must first be selected. If you're on a laptop, you may need to press Shift + Fn + F6. |
| Take Screenshot | Print Screen      | Screenshots are saved to your Pictures folder.                                           |

## Selecting a preset
Presets are how ReShade is configured to use shaders and textures, and it's what you use to choose how you want to enhance your graphics. To select a preset, open the menu with Shift + Tab, and select the dropdown beneath the tabs to show all available presets to pick from. 

<img width="480" alt="RobloxPlayerBeta_0GKxSpHFF7" src="https://user-images.githubusercontent.com/41478239/218868315-ba2656b9-577a-4c14-8104-ff026fd4259a.png">

If you don't have any available, you can either enable the use of Extravi's ReShade presets through the Integrations menu, or add your own as detailed below.

After you've selected a preset, you can use Shift + F6 as detailed above for toggling whether shaders should be enabled or not.

## Adding your own presets and shaders
While Bloxstrap provides Extravi's ReShade presets as a great way to enhance Roblox's graphics, it also provides the ability to install custom shaders and presets.

First, you'll need to open up the ReShade folder that holds all the resources for ReShade to use.

![explorer_BHl8rGiJU1](https://user-images.githubusercontent.com/41478239/218869942-d1c56a16-329c-4f49-8a58-bba926787e51.png)

To install custom presets, just copy the necessary .ini files to the Presets folder. Though, you may also need to add additional shaders and textures.

If you have Extravi's ReShade presets enabled, you likely won't have to add any extra shaders and textures as it already includes a lot of the common widely-used ReShade shaders:
* [AlucardDH's ReShade Shaders](https://github.com/AlucardDH/dh-reshade-shaders)
* [AstrayFX by BlueSkyDefender](https://github.com/BlueSkyDefender/AstrayFX)
* [brussel1's ReShade Shaders](https://github.com/brussell1/Shaders)
* [Depth3D by BlueSkyDefender](https://github.com/BlueSkyDefender/Depth3D)
* [Glamarye Fast Effects by rj200](https://github.com/rj200/Glamarye_Fast_Effects_for_ReShade)
* [NiceGuy Shaders by mj-eshan](https://github.com/mj-ehsan/NiceGuy-Shaders)
* [prod80's ReShade repository](https://github.com/prod80/prod80-ReShade-Repository)
* [qUINT by martymcmodding](https://github.com/martymcmodding/qUINT)
* [SweetFX by CeeJayDK](https://github.com/CeeJayDK/SweetFX)

If you still need to install shaders (known as effects), simply copy the necessary files to the Shaders folder. The same goes for textures, where you copy them to the Textures folder. You could alternatively create and copy to organized subfolders like how Bloxstrap does them. Though, you'll have to configure ReShade to look in those folders, so just copying them to the folder is the simplest way.
