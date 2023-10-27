# Notice
As of October 25th, Roblox released an update that breaks a bunch of stuff. [Read about it here if you haven't yet](https://github.com/pizzaboxer/bloxstrap/issues/828).

---

If you're encountering Roblox crashes, or Roblox just doesn't show when it should be launching, it's very likely not a Bloxstrap problem, but is a problem with Roblox itself. Nonetheless, this page should help detail potential solutions.

At the very least, if you're using Bloxstrap, you should first check to see if it's possibly being caused by that. You can do that by temporarily switching back to the [normal Roblox bootstrapper](https://github.com/pizzaboxer/bloxstrap/wiki/Switching-between-Roblox-and-Bloxstrap). If your problem is only happening with Bloxstrap, then [please open an issue](https://github.com/pizzaboxer/bloxstrap/issues). Otherwise, it's very likely a problem with Roblox itself.

**Keep the following in mind:** This page is not a definitive guide, but it merely outlines everything that I know. From what I have personally seen, these were the most common solutions that worked. It's possible that these solutions may not apply to you, in which case, I can't really help.

## Roblox launches, but crashes on window minimize
This is because of a bug with Roblox's Vulkan renderer, and so only happens if you have your rendering mode set to Vulkan. If you're having problems with it, it's better to just avoid using Vulkan for now, and keep your rendering mode on Automatic. 

## Roblox crashes at launch, at complete random, or doesn't launch at all

As of recently, Roblox has been releasing major updates that can make things more problematic. Sudden crashes are a common problem with many people who don't even use Bloxstrap. Here's some relevant DevForum threads below, showing how common this problem is.

- [Roblox Windows Crashes - Bug Reports / Engine Bugs - DevForum | Roblox](https://devforum.roblox.com/t/roblox-windows-crashes/2321961?u=xtremeguy2256)
- [Roblox Player crashing instantly - Help and Feedback / Platform Usage Support - DevForum | Roblox](https://devforum.roblox.com/t/roblox-player-crashing-instantly/2322845?u=xtremeguy2256)
- [Roblox games load for about 3 seconds then instantly crash - Bug Reports / Engine Bugs - DevForum | Roblox](https://devforum.roblox.com/t/roblox-games-load-for-about-3-seconds-then-instantly-crash/2309871?u=xtremeguy2256)

There's several reasons for why this could be happening.

### You're using the Vulkan renderer

Over time, Roblox's Vulkan implementation on PC has become more and more unstable. Fair enough, since it was only designed to be used on Android. Anyway, as of September 13th, it's come to the point where it can even prevent Roblox from launching completely. if you have it as your preferred rendering mode, chances are it's the reason why Roblox isn't launching. Set your rendering mode in the menu to Automatic, and see if that fixes it.


### Software running on your computer is conflicting with Roblox 

So far, there's two symptoms of this:

 - If Roblox is crashing instantly on startup, then it's likely that Hyperion is detecting what it thinks is a cheat. 
 - If Roblox is consistently crashing in the middle of playing, _**but not within the first minute of launching**_, then it's likely that Hyperion is suspicious of something, and self-crashes after some period of time. This only happens if:
   - The application keeps a process handle open for the Roblox game client for **at least one minute**.
   - The application is not code signed.

It's a good idea to briefly examine any utility programs you have installed that are running in the background. If you find any, make sure they're not running and see if anything changes.

#### Known cases

- MacType - this can be avoided by adding `RobloxPlayerBeta.exe` to MacType's blacklist. (sources: [1](https://github.com/pizzaboxer/bloxstrap/assets/41478239/7d96250c-a365-4faf-b623-b8393be5319f), [2](https://github.com/pizzaboxer/bloxstrap/assets/41478239/462738e2-bcc0-4616-8787-3e5539b05f95))
- GPU tweaking tools, specifically RTSS or MSI Afterburner - this can be avoided by making sure they are not active when launching Roblox. They can be reopened after Roblox launches.
- Magic Borderless. [(source)](https://github.com/pizzaboxer/bloxstrap/issues/449#issuecomment-1652463552)
- Antivirus software. Currently the only known cause of this is Bitdefender. If you use it, be sure to disable "Advanced Threat Defense". [(source)](https://github.com/pizzaboxer/bloxstrap/issues/824#issuecomment-1780478079)

### Some files stored in your cache are problematic

Is Roblox crashing instantly on startup, but the problem of running software doesn't seem to apply to you? Well, maybe this could be your fix. [A lot of people have noticed](https://devforum.roblox.com/t/resolved-roblox-instantly-crashes-on-launch/2335822/6?u=xtremeguy2256) that clearing the Windows thumbnail cache turns out to fix any Hyperion related crashes. You can do this by opening Windows Disk Clean-up (`cleanmgr.exe`), choosing your Windows drive, and opting to clean up thumbnails.

<img src="https://github.com/pizzaboxer/bloxstrap/assets/41478239/b8eb5c71-f840-4ea0-8a98-1cc423e87e3b" width="320" />