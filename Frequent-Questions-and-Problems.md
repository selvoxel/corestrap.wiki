This page contains all the frequent questions and common problems that you may encounter. See the page index over on the side to get to the topic that you need.

### Bloxstrap doesn't open when trying to run it

This is very likely due to a mismatched .NET runtime version. At the very least, be sure you have the latest version installed. [Download it here](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-6.0.16-windows-x64-installer).

### Roblox randomly crashes in the middle of a game (March 8th 2023)

This is not a Bloxstrap problem, but is currently due to Roblox's new Hyperion/64-bit client update. Sudden crashes are a common problem with the new update with many people who don't use Bloxstrap. There's currently no way around it.

### Roblox crashes when minimizing the window (March 8th 2023)

This is not a Bloxstrap problem, but is currently due to a bug with Roblox's Vulkan renderer. There's a potential fix for it that you can enable by setting the flag `FFlagRenderVulkanFixMinimizeWindow` to `True` in ClientAppSettings.json, however this won't work for everyone. It's better to just avoid using Vulkan for now, and keep your rendering mode on Automatic. 