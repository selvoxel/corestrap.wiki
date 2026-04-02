# Bloxstrap v2.11.2: The Studio Update

## Additions
- **Studio support released**
  - Open the Bloxstrap menu and press the "Launch Roblox Studio" option to choose to have Bloxstrap be your primary Roblox Studio bootstrapper.
- Fast Flag editor unhidden (for those who have Studio installed)
  - Added a warning regarding the Fast Flag allowlist update to the Fast Flag editor
- Added a warning regarding the Fast Flag allowlist update to the Fast Flag editor
- New buttons on the menu that take you to the Bloxstrap Wiki and Bloxstrap's Roblox community

## Changes
- Updated the activity watcher to be more efficient
- Updated the wording when adding new FInts to specify that integers are expected
- Background update free space requirement changed from 3GB to 5GB
- Updated translations
  - Some translations have been removed due to lack of translators

## Bug fixes
- (potentially) Fixed the `Access to the path 'X' is denied.` error
- Fixed creating shortcuts sometimes throwing errors
- Fixed a logic error with cleaning up the versions directory
- Fixed experiences using BloxstrapRPC being able to overwrite the user's thumbnail when ShowAccountOnRichPresence is on (thanks @GoingCrazyDude)



### Changes between 2.11.2 and 2.11.0
- Removed the "`The method or operation is not implemented` error" fix as it was being problematic
- I forgot to update the version number in 2.11.1, so I have to release another hotfix