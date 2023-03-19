By default, Bloxstrap provides three mod presets for enabling the old death sound, mouse cursor, and disabling the desktop app, easily and quickly. Though, you may want to add your own mods to customize further.

Before starting, you'll have to open your mods folder through the Bloxstrap Menu.

![image](https://user-images.githubusercontent.com/41478239/218872534-57606104-9c94-4c2f-a6ca-4e0c0ac764a5.png)

The mods folder is where you can apply modifications to Roblox files while ensuring that they're preserved whenever Roblox updates.

The Roblox game client is stored in a version folder, where mods are automatically applied to whenever Roblox launches. You can think of the mods folder as a reflection of the version folder.

[![image](https://user-images.githubusercontent.com/41478239/218873248-787b5f92-1346-41fc-9449-874e5411df83.png)](https://user-images.githubusercontent.com/41478239/218873248-787b5f92-1346-41fc-9449-874e5411df83.png)

For example, placing a file at `content\sounds\ouch.ogg` in the mods folder will automatically copy to and overwrite `content\sounds\ouch.ogg` in the version folder. In this case, it replaces the death sound, which the old death sound preset does.

When you remove a file, Bloxstrap restores the original version of the file the next time Roblox launches if it existed before.

The folder is also used for handling mod presets and files for integrations like ReShade (dxgi.dll and ReShade.ini), so if you find any files or folders that already exist, you can safely ignore them.

## What if I don't want to make my own?

You don't have to! You can use any existing Roblox file mod packs with Bloxstrap. A good place to look would be on [GameBanana](https://gamebanana.com/games/2879), which is where most people choose to share their mods. Keep in mind that whatever files or folders you're guided to place into your version folder, you place into the mods folder instead.