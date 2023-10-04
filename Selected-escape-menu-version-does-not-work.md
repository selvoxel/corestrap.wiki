If you're trying to use either the Version 1 or Version 2 escape menu, but you're getting the Version 4 style instead, then it's because Roblox changed something that I accidentally overlooked. To fix it, simply open the Bloxstrap Menu, go to the FastFlags tab, open the FastFlag editor, and add the following entry:

```json
{"FFlagEnableInGameMenuModernization": "False"}
```

![image](https://github.com/pizzaboxer/bloxstrap/assets/41478239/dab735b1-ae04-41ae-a02b-6a4289695459)

After you've added it, save your settings, and join a game. You should be able to use the old menus again.