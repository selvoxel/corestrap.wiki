People are expressing concern over whether Bloxstrap is still fine to use with the new Hyperion update that's been out since about April 19th, and is slowly being rolled out to more people. I'm briefly writing this to address those concerns, as I can see where they're come from.

Remember that Bloxstrap really does nothing more than launch Roblox. It in no way directly interacts with Roblox while it is running, like how rbxfpsunlocker or a script executor would. There's really no reason for this to be picked up as a threat by Roblox, as in the end, it does the exact same thing that the official Roblox bootstrapper does.

If you've read v2.2.0's release notes, you'll see the effort I've made to ensure that Hyperion isn't a problem. Making a workaround for ReShade by not using the Hyperion update at all, opting to replace rbxfpsunlocker for a more official and stable solution, ensuring that Bloxstrap doesn't accidentally set off Hyperion, etc.

About that last one, if you're wondering what's with that, it's because Bloxstrap has to run in the background while Roblox is running depending on what options you have enabled. The way I was checking for when the Roblox process had exited was causing Hyperion to trip (and a Roblox staff member more or less confirmed that's why it was happening), but that's been fixed now and everything works fine.

in short, it's really nothing you have to worry about.