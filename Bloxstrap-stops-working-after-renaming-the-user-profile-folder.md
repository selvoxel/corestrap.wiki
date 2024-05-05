Your user profile folder is the folder at `C:\Users\<your username>`. The way Bloxstrap currently works is kind of weird and it depends heavily on this not changing, so changing it will cause problems. We are planning to make this better though.

To fix this, open the Windows Registry Editor, go to `HKEY_CURRENT_USER\SOFTWARE\Bloxstrap`, and update the `InstallLocation` property to point to the correct path.

![image](https://github.com/pizzaboxer/bloxstrap/assets/41478239/e707e3ba-9bc1-4028-b1aa-75b07605831b)
