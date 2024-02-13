While Bloxstrap only officially supports Windows, it's possible to get it to working to some extent on Linux with Wine.

> [!WARNING]
> We don't officially recommend doing this. We don't guarantee any stability, or that we will be able to help you with any issues you may encounter.
> 
> You'll be fairly limited in what you can do as you won't be able to launch Roblox from your web browser, only through the desktop app, and that only partially works. 
> 
> We suggest that you use something native like [Vinegar](https://github.com/vinegarhq/vinegar) instead. Nonetheless, if you want to try and get Bloxstrap working on Linux, then this is for you.

This guide will be making use of [Bottles](https://usebottles.com/), a wrapper for Wine. [Install it](https://usebottles.com/download/) if you don't yet have it.

## 1. Create and configure the Bottle

Open Bottles, create a new Bottle, and choose the 'Gaming' enviornment, Name it 'Bloxstrap' as this bottle will be specific to Bloxstrap, and create it.

After it's created, go to your Bottles, select the one you just created for Bloxstrap, and install dependencies for `dotnetcoredesktop6` and `webview2`. **Do not install the urlmon dependency**.

After you've installed the dependencies, download the Bloxstrap executable and add it as a shortcut. When browsing for the executable, you may need to change the filter in the bottom right of the file picker window to 'All Files'. 

## 2. Running and installing Bloxstrap

Run the shortcut after you've added it. Bloxstrap should open, and you should be greeted with the familiar menu.

![image](https://github.com/pizzaboxer/bloxstrap/assets/41478239/4046d2d9-5ca8-435a-ab9e-4123dd3f6f4e)

It'll typically default to displaying in light theme. Dark theme makes the text much more readable, which you can enable in the Appearance tab.

From here, you just configure and install it as you normally would.

## 3. Using Roblox

For the most part, Roblox should work normally. However, Roblox uses WebView2 for displaying browser pages, which is incredibly broken under Wine. 

When logging into your Roblox account, you should opt to login through another device instead of using username/password.

This also means you should be wary of using the Desktop app, as WebView2 windows will be used for things like showing server lists, etc.

Other than that, Roblox should work mostly fine.

![image](https://github.com/pizzaboxer/bloxstrap/assets/41478239/5f2163a7-9edc-41b9-b333-fc695ee8d687)

## 4. Creating the other shortcuts

You'll now need to create the other shortcuts for Bloxstrap's other functions. We'll create three: one for starting Roblox, one for opening the menu, and one for uninstalling it.

Rename the shortcut you originally created to 'Play Roblox', and then add two new shortcuts for the Bloxstrap executable.
 - Rename one to 'Bloxstrap Menu', and set its command arguments to `-menu`.
 - Rename the other one to 'Uninstall Bloxstrap', and set its command arguments to `-uninstall`.

![image](https://github.com/pizzaboxer/bloxstrap/assets/41478239/0924208c-a736-4d00-821e-b2b7c74656e1)

## Special thanks

This guide was created initially by @user1126s.