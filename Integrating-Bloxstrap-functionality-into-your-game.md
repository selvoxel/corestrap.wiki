## Notice: this feature is preliminary, and will be subject to heavy change. Be prepared to update your code if a new version releases.

If you're a game developer on Roblox, you may be interested in utilizing the features that Bloxstrap has to offer - but how? Bloxstrap features the ability for one-way data communication between Roblox scripts and Bloxstrap, thanks to [activity tracking](https://github.com/pizzaboxer/bloxstrap/wiki/What-is-activity-tracking%3F). This feature is known as game messaging, and is fairly straightforward. Here's a [video](https://www.youtube.com/watch?v=8yGinJMO1Ms) demonstrating what it can do, specifically setting a user's rich presence status [from in-game](https://www.roblox.com/games/13307536247/bloxstrap-message-testing).

Using this feature, you can send a message from a Roblox script, in order to invoke a command inside Bloxstrap. The message is formatted as JSON, with the following structure:

```json
{
    "command": "<string>",
    "data": "<string>"
}
```

This JSON is printed to the player's output as a string, prepended with '`[SendBloxstrapMessage]`'. Here's a basic example that should show you how this works.

```lua
print('[SendBloxstrapMessage] {"command":"SetPresenceStatus", "data":"Testing custom presence"}')
```

Though, ideally you should be properly encoding a JSON string through HttpService.

```lua
local message = game:GetService("HttpService"):JSONEncode({
    ["command"] = "SetPresenceStatus", 
    ["data"] = "Testing custom presence"
})
	
print('[SendBloxstrapMessage] ' .. message)
```

Seriously, that's about all you need to do.

## Available commands

The following commands are made available:

 - `SetPresenceStatus` - Sets the status text of the current player's Discord rich presence.
 - ...and that's it (for now) lol

For reference, [these are the parts](https://github.com/pizzaboxer/bloxstrap/assets/41478239/1a064a8b-67d4-4d48-8968-34b922f0f874) of the rich presence that can be changed.

Now that I think about it, it would've been a lot less confusing to just call this an RPC. Oh well.