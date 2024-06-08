If you're encountering Roblox crashes, or Roblox just doesn't show when it should be launching, it's very likely not a Bloxstrap problem, but is a problem with Roblox itself. Nonetheless, this page should help detail potential solutions.

At the very least, if you're using Bloxstrap, you should first check to see if it's possibly being caused by that. You can do that by temporarily switching back to the [normal Roblox bootstrapper](https://github.com/pizzaboxer/bloxstrap/wiki/Switching-between-Roblox-and-Bloxstrap). If your problem is only happening with Bloxstrap and is not addressed here, then [please open an issue](https://github.com/pizzaboxer/bloxstrap/issues). Otherwise, it's very likely a problem with Roblox itself.

**Keep the following in mind:** This page is not a definitive guide, but it merely outlines everything that I know. From what I have personally seen, these were the most common solutions that worked. It's possible that these solutions may not apply to you, in which case, I can't really help. Though, there's several reasons for why this could be happening.

----

There are several variants of this issue that you can encounter when launching Roblox:
- **(a)** The RobloxPlayerBeta process exits instantly after trying to launch it
- **(b)** The RobloxPlayerBeta process stays running, but it just hangs around in the background and doesn't do anything
- **(c)** Roblox opens, but crashes instantly after opening
- **(d)** Roblox opens fine, but a crash happens sometime later, and this happens consistently
- **(e)** An error dialog saying 'Unapproved third-party applications or extensions detected' appears
- **(f)** An error dialog saying 'Roblox has timed out' appears

Each one of these have their unique traits (identified by the letters), and so each potential fix will be labelled accordingly. 

Identify which type of issue you're having, then navigate to a topic which describes your issue:

- **(a) (b) (d) (e)** Software running on your computer is conflicting with Roblox [(→)](#a-b-d-e-software-running-on-your-computer-is-conflicting-with-roblox)
- **(c)** Some files stored in your cache may be problematic [(→)](#c-some-files-stored-in-your-cache-may-be-problematic)
- **(a) (b)** You're using an Insider Preview build of Windows [(→)](#a-b-youre-using-an-insider-preview-build-of-windows)
- **(b) (d) (f)** [Bloxstrap only] Your FastFlag configuration is unstable [(→)](#b-d-f-bloxstrap-only-your-fastflag-configuration-is-unstable)
- **(d)** [Bloxstrap only] Your configured framerate limit is causing issues [(→)](#d-bloxstrap-only-your-configured-framerate-limit-is-causing-issues)
- **(d)** [Bloxstrap only] You have opted to disable the desktop app [(→)](#d-bloxstrap-only-you-have-opted-to-disable-the-desktop-app)
- **(c)** [Bloxstrap only] You have a custom font configured [(→)](#c-bloxstrap-only-you-have-a-custom-font-configured)

---

## (a) (b) (d) (e) Software running on your computer is conflicting with Roblox 

There's a few potential links to this:

 - (a) (b) - If Roblox just generally isn't opening, then it's likely that Hyperion is detecting what it thinks is a cheat. Known cases include:
   - GPU tweaking tools, specifically RTSS or MSI Afterburner - this can be avoided by making sure they are not active when launching Roblox. They can be reopened after Roblox launches.
   - Bad input devices/drivers - make sure that you have no other input devices (game controllers, [steering wheels](https://devforum.roblox.com/t/logitech-g923-crashes-roblox-upon-boot/2764057), etc) connected.

 - (d) - If Roblox is crashing _**around one minute after launching**_, then it's likely that Hyperion is suspicious of something, and self-crashes after some period of time. This only happens if:
   - The application keeps a process handle open for the Roblox game client for **at least one minute**.
   - The application is not code signed.

   Known cases of this include:
   - MacType - this can be avoided by adding `RobloxPlayerBeta.exe` to MacType's blacklist. (sources: [1](https://github.com/pizzaboxer/bloxstrap/assets/41478239/7d96250c-a365-4faf-b623-b8393be5319f), [2](https://github.com/pizzaboxer/bloxstrap/assets/41478239/462738e2-bcc0-4616-8787-3e5539b05f95))
   - Magic Borderless. [(source)](https://github.com/pizzaboxer/bloxstrap/issues/449#issuecomment-1652463552)
   - Stardock WindowBlinds. (sources: [1](https://github.com/pizzaboxer/bloxstrap/assets/41478239/70be6218-c872-4809-83be-de76607de43c), [2](https://github.com/pizzaboxer/bloxstrap/issues/635#issuecomment-2156171693))

 - (e) - If you're getting this error dialog, something running in the background is trying to mess with Roblox. The most common case of this are mutliplayer games running in the background, like Fortnite, as their anticheats interfere with Roblox.

It's a good idea to briefly examine any utility programs you have installed that are running in the background. If you find any, make sure they're not running and see if anything changes.

## (c) Some files stored in your cache may be problematic

There may be some files in your cache that Roblox doesn't like, as [a lot of people have noticed](https://devforum.roblox.com/t/resolved-roblox-instantly-crashes-on-launch/2335822/6?u=xtremeguy2256) that clearing the Windows thumbnail cache turns out to fix any Hyperion related crashes. You can do this by opening Windows Disk Clean-up (`cleanmgr.exe`), choosing your Windows drive, and opting to clean up thumbnails.

<img src="https://i.imgur.com/i2w1F84.png" width="320" />

## (a) (b) You're using an Insider Preview build of Windows

The Roblox game client is very well known for not working well with Insider Preview builds of Windows. If you're using one and Roblox isn't working for you, this could very likely be the reason as to why.

To possibly resolve your issue, you would either have to wait for a new build to release and see if the issue is fixed by then, or downgrade to an older build, or just stick to using a stable version of Windows.

## (b) (d) (f) [Bloxstrap only] Your FastFlag configuration is unstable

> [!IMPORTANT]
>
> Please read the warning at the top of '[A guide to FastFlags](https://github.com/pizzaboxer/bloxstrap/wiki/A-guide-to-FastFlags)' if you haven't yet.

Please review what you have configured in the FastFlag editor (that shows the table list). By default, it is empty. If you have opted to add your own flag configurations, or you otherwise find that it is not empty, it is very likely that something in there is making Roblox unstable. Please remove all of them (using Ctrl+A to highlight all) and see if your issue goes away.

**Again, we only advise you to use the editor if you know what you're doing. Do not use it to blindly paste in massive lists of flags.**

You can back them up beforehand by opening the mods folder, and copying ClientSettings\ClientAppSettings.json somewhere else before you remove them. Afterwards, you can re-import it by opening it in a text editor, copying its contents, and choosing to "Import JSON" in the editor.

## (d) [Bloxstrap only] Your configured framerate limit is causing issues

If Roblox is crashing when you're teleporting between games/servers, it could be [because of the framerate limit flag](https://github.com/pizzaboxer/bloxstrap/wiki/A-guide-to-FastFlags#framerate-limit). This is an incredibly rare issue, but it can happen. If you're encountering this, try setting your framerate limit to zero to effectively revert it to defaults. You'll unfortunately just have to stick with not uncapping your FPS if it happens to be the case.

## (d) [Bloxstrap only] You have opted to disable the desktop app

If you've enabled this options in the Mods section of the Bloxstrap Menu, it could be causing your crashing issues. The way we currently handle desktop app disabling is a little weird, and we do plan on making it a lot less terrible. Try disabling the option if you have it enabled.

## (c) [Bloxstrap only] You have a custom font configured

If you've opted to use a custom font, try removing it. Roblox won't be compatible with all font files, and in some cases an incompatible font can even stop it from launching entirely. If you're running into this problem, your luck might be better using .otf fonts instead of .ttf fonts.

Also, **be sure that you're actually applying the font correctly!** When you download a font online, it'll likely be in a zip archive that you need to extract first. Valid font files are .ttf or .otf files only. If you don't do this, it will break Roblox. If you're having to change the file browser filter from "Font files" to "All files" when choosing your font, you're doing something wrong.