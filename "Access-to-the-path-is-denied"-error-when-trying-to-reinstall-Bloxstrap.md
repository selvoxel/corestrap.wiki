This information page only applies for the following error:

```
System.UnauthorizedAccessException: Access to the path 'C:\Users\xxxx\AppData\Local\Bloxstrap\Bloxstrap.exe' is denied.
```

Ignore the information provided here if your error message does not contain the same file path. If it does, keep reading.

This only happens if you try to reinstall Bloxstrap. It's a bug that we haven't yet been fully able to squash primarily because Windows is stupid, but you can fix it yourself by doing one of the following:
- Restarting your PC
- Deleting the folder at `%localappdata%\Bloxstrap` manually

Also, if you're trying to reinstall Bloxstrap only because Roblox isn't working, [consider reading this](https://github.com/pizzaboxer/bloxstrap/wiki/Roblox-crashes-or-does-not-launch).