# NOTE: v2.9.0 is not production ready

Bro got changes in 2011

## Additions
 - **Custom Themes**
   - No documentation has been written yet, I hope you all are able to figure it out :)
 - **Background Updates** (opt-out in Bootstrapper menu)
   - Not highly recommended for slow networks, opt-out can be found in the Bootstrapper menu
 - **Return of multi-instancing**
 - Better modification copying error handling
 - New launch arguments
   - `-version`, `-channel`, `-force`
 - Added new package to the Licenses page
 - Bumped package versions

## Removals
 - Windows 7 & 8.1 support
   - Sorry, not my choice.
 - Behind production checks for distribution channels
   - These old checks interfere with Roblox AB tests.

## Bug fixes
 - Fixed the client-version fall back not properly handling channel errors