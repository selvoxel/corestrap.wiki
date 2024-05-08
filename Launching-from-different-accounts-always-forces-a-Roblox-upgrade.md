If you use feature that enables launching multiple instances, you may also encounter the problem of no mods or changes being applied to any new instances launched.

This happens due to a collection of oversights in how Bloxstrap works. It happens if the accounts you're launching on are enrolled to different client channels, where a channel change will force an upgrade. After an upgrade, configured mods won't apply as the process will be skipped if Roblox is already running, which it will be if you're launching multiple instances.

This issue should hopefully be fixed soon in a future version. For now, you can temporarily fix it by forcing yourself to stay on the production channel, which you can do by following these steps:

1. Open Bloxstrap's installation folder at `%localappdata%\Bloxstrap` or wherever you installed it
2. Edit `Settings.json` in a text editor (just use Notepad if you don't have any)
3. Ensure that these two specific settings are configured as follows:

```json
    "Channel": "LIVE",
    "ChannelChangeMode": 2,
```

4. Save and close your text editor.

From there, you shouldn't have any more issues with launching multiple instances.