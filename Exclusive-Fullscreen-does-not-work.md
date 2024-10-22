The ability to enter Exclusive Fullscreen is supposed to always be enabled. In 2.8.0, we accidentally removed the code that ensures the Fast Flag for it is always there. So, you may need to add the flag yourself.

To ensure that Exclusive Fullscreen is working, go to the Engine Settings tab, scroll down, open the Fast Flag editor (read and acknowledge the warning if prompted), and click "Show preset flags".

Ensure that there is a flag name present for `FFlagHandleAltEnterFullscreenManually` present with its value set to `False`. If it isn't there, then add it. Be sure to copy-paste the name instead of typing it out manually.

If it still doesn't work, then consider seeing "Fast Flags are not applying" [(→)](https://github.com/bloxstraplabs/bloxstrap/wiki/Manual-configuration-of-Fast-Flag-management)