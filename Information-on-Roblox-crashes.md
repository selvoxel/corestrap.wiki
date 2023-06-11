If you're encountering Roblox crashes, it's very likely not a Bloxstrap problem, but is a problem with Roblox itself.

## Crashing only when minimizing Roblox
This is because of a bug with Roblox's Vulkan renderer, and so only happens if you have your rendering mode set to Vulkan. There's a potential fix for it that you can enable by setting the flag `FFlagRenderVulkanFixMinimizeWindow` to `True` in ClientAppSettings.json, however this won't work for everyone. It's better to just avoid using Vulkan for now, and keep your rendering mode on Automatic. 

## Crashing at complete random
That's because of Roblox's new Hyperion/64-bit client update. Sudden crashes are a common problem with many people who don't even use Bloxstrap. Here's some relevant DevForum threads below, showing how common this problem is.

- [Roblox Windows Crashes - Bug Reports / Engine Bugs - DevForum | Roblox](https://devforum.roblox.com/t/roblox-windows-crashes/2321961?u=xtremeguy2256)
- [Roblox Player crashing instantly - Help and Feedback / Platform Usage Support - DevForum | Roblox](https://devforum.roblox.com/t/roblox-player-crashing-instantly/2322845?u=xtremeguy2256)
- [Roblox games load for about 3 seconds then instantly crash - Bug Reports / Engine Bugs - DevForum | Roblox](https://devforum.roblox.com/t/roblox-games-load-for-about-3-seconds-then-instantly-crash/2309871?u=xtremeguy2256)

There's one of two possible reasons for why this is happening to you.

### Hyperion is detecting "badware"

In this case, "badware" is the name given to any software running on your system that Hyperion determines to potentially be malicious, and intentionally self-crashes if it ever detects it. Typically, Hyperion determines this if the two following conditions are met: 

- The application keeps a process handle open for the Roblox game client for **at least one minute**.
- The application is not code signed.

It's a good idea to briefly examine any utility programs you have installed that are running in the background. If you find any, make sure they're not running and see if anything changes.

**Known cases of "badware"**

- MacType - this can be avoided by adding `RobloxPlayerBeta.exe` to MacType's blacklist. (sources: [1](https://github.com/pizzaboxer/bloxstrap/assets/41478239/7d96250c-a365-4faf-b623-b8393be5319f), [2](https://github.com/pizzaboxer/bloxstrap/assets/41478239/462738e2-bcc0-4616-8787-3e5539b05f95))

### Hyperion doesn't like some of your cached files

The first solution doesn't apply to you? Well, maybe this one does. [A lot of people have noticed](https://devforum.roblox.com/t/resolved-roblox-instantly-crashes-on-launch/2335822/6?u=xtremeguy2256) that clearing the Windows thumbnail cache turns out to fix any Hyperion related crashes. You can do this by opening Windows Disk Clean-up, choosing your Windows drive, and opting to clean up thumbnails.

<img src="https://github.com/pizzaboxer/bloxstrap/assets/41478239/b8eb5c71-f840-4ea0-8a98-1cc423e87e3b" width="320" />

How and why does this happen? No idea, I'd really like to know too! It's really not clear if Hyperion is actually detecting something, or if it's just being stupid. It's probably just being stupid.

If you can't find Disk Clean-up, try directly searching for `cleanmgr.exe`.