This is a known bug with Bloxstrap and is planned to be fixed soon.

It happens because connectivity checks are made with multiple sources, but they're all done synchronously with a 30-second timeout. If you're particularly unlucky and your attempts to connect to a source are timing out for whatever reason, then Bloxstrap will wait 30 seconds before moving onto the next one.

If you're encountering this, it's recommended to [temporarily switch back to the original launcher](https://github.com/pizzaboxer/bloxstrap/wiki/Switching-between-Roblox-and-Bloxstrap). Because this stems from a source connectivity problem, you should try using Bloxstrap again after a day or two to see if the issue has been fixed.