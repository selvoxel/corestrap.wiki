In Bloxstrap 2.7.0, there was an option that allowed you to enable/disable the application of fast flags, like this:

![image](https://github.com/user-attachments/assets/4f96fd25-43fc-4159-a0d7-cbdbe147e27d)

In 2.8.0, this option was mistakenly removed. Sorry about that - it'll be back in the next version, which we'll release within the next week.

While the toggle was removed, the functionality still exists. If you're finding that your flags aren't applying, or that exclusive fullscreen won't work, it may be because you had this toggle disabled prior to updating to 2.8.0.

In the meantime, you can manually configure the toggle. To do that, open the Bloxstrap installation folder (default location is at `%localappdata%\Bloxstrap\`), and open Settings.json in a text editor (like Notepad).

Locate the "UseFastFlagManager" attribute, and from there you can toggle the option by changing its value between "true" and "false". Make sure you keep the comma at the end.

![image](https://github.com/user-attachments/assets/03b4d640-633a-4eb8-a69d-f22b87aaf62c)
