You have just been automatically upgraded to Bloxstrap v2.8.1. Here's what's new in this version:

Hi! This is a minor patch to [2.8.0](https://github.com/bloxstraplabs/bloxstrap/releases/tag/v2.8.0) that fixes and improves a bunch of issues.

Because this had to be released on short notice, if you're not using Bloxstrap in English then you may notice some stuff that hasn't been translated. We also didn't get time to do proper testing, so if you encounter any bugs or issues then please report them. Sorry about that.

## Removals
- The engine settings preset for the Roblox escape menu version has been removed. It's become increasingly unstable overtime as Roblox continues to make breaking changes to how it works. It may be readded at a later date when we can support it properly.

## Additions

- We've made changes to what analytics we collect. We no longer log package download states, but we do now log exceptions that occur. See the [privacy policy](https://github.com/bloxstraplabs/bloxstrap/wiki/Privacy-Policy#analytical-functionality) for more information about that.
- In the main menu, pressing the tab key now jumps to selecting the "Launch Roblox" button.
- We've added the ability to easily export diagnostic data through Bloxstrap Settings.
- We've also added the ability to use the classic Bloxstrap logo in the bootstrapper, for those who fear change.
- This is the first release of Bloxstrap to be code-signed. Thank you to the [SignPath Foundation](https://signpath.org/) for supporting us with a free certificate!

## Bug fixes

- Roblox launch detection has been improved, and should no longer false flag for some users.
- Roblox can now be run as an Administrator.
- Firefox launch issues should now be fixed.
- Fixed connectivity errors in the bootstrapper not being properly handled.
- Improved Roblox upgrade reliability.
- Fixed an issue where deleting a modded file could cause an exception on launch.
- Fixed the "Open log file" option not showing in the activity tracker menu.
- Fixed exclusive fullscreen not working, and the "Allow Bloxstrap to manage Fast Flags" option is now back.
- Fixed a bug where choosing an emoji mod preset could cause an exception.
- Fixed issues with phantom Bloxstrap processes hanging in the background.