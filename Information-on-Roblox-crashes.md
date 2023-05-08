If you're encountering Roblox crashes, it's very likely not a Bloxstrap problem, but is a problem with Roblox itself.

### Crashing only when minimizing Roblox
This is because of a bug with Roblox's Vulkan renderer, and so only happens if you have your rendering mode set to Vulkan. There's a potential fix for it that you can enable by setting the flag `FFlagRenderVulkanFixMinimizeWindow` to `True` in ClientAppSettings.json, however this won't work for everyone. It's better to just avoid using Vulkan for now, and keep your rendering mode on Automatic. 

### Crashing at complete random
That's because of Roblox's new Hyperion/64-bit client update. Sudden crashes are a common problem with the new update with many people who don't use Bloxstrap. There's currently no way around it, and you'll just have to wait for Roblox to fix it. Here's some relevant DevForum threads below, showing how common this problem is.

- [Roblox Windows Crashes - Bug Reports / Engine Bugs - DevForum | Roblox](https://devforum.roblox.com/t/roblox-windows-crashes/2321961?u=xtremeguy2256)
- [Roblox Player crashing instantly - Help and Feedback / Platform Usage Support - DevForum | Roblox](https://devforum.roblox.com/t/roblox-player-crashing-instantly/2322845?u=xtremeguy2256)
- [Roblox games load for about 3 seconds then instantly crash - Bug Reports / Engine Bugs - DevForum | Roblox](https://devforum.roblox.com/t/roblox-games-load-for-about-3-seconds-then-instantly-crash/2309871?u=xtremeguy2256)