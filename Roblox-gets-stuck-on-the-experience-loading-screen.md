Do you get stuck on the experience loading screen when trying to join a game, kind of like this? Most notably, it looks a little grey.

![image](https://github.com/pizzaboxer/bloxstrap/assets/41478239/433c91db-3e4f-4cf0-a89e-0f1373db129e)

You've probably enabled the new chrome menu by setting a bunch of flags for it. Unfortunately, it's kind of bugged out right now, and it has like a 0.01% chance of breaking the loading screen. All you have to do is delete the flags you've set for it. These are the flags that configure it to be enabled, which you should delete if you have them set:

```
- FFlagEnableInGameMenuChrome
- FStringInGameMenuChromeForcedUserIds
```