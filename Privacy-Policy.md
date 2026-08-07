# Last updated: **August 7, 2026**

Empo is an open-source RPG Maker game player for iOS. Your privacy is simple: we don't collect anything.

## Data we collect
None.
Empo does not collect, transmit, or share any personal data. There are no analytics, no crash reporters, no advertising SDKs, and no user accounts.

## Data stored on your device
Empo stores the following data locally on your device. None of it leaves your device.
- Game files you import live in the app's Documents directory.
- Save files usually live in a shared Data directory, so game updates and re-imports keep your progress. Some games keep their save files inside their own game folder instead.
- Imports can also create a Rescued Saves folder and a Duplicate Games folder.
- Layout profiles you create live in a Profiles directory.
- App preferences (theme, display mode, and similar) live in UserDefaults.
- Per-game settings live as JSON files next to your game data.
- Debug logs, when you enable them in Settings, live in each game's Logs folder.

You can browse all of this in the Files app, under Empo. You can delete all of it at any time: delete the files, or delete the app.

## Camera and photos
Empo asks for camera access when you take a photo for custom game artwork. You can also pick an image from your photo library; iOS gives Empo only the image you pick. Artwork stays on your device.

## Bluetooth
Empo links the CoreBluetooth framework only because SDL2 uses it for game controller discovery. Empo does not collect or transmit Bluetooth data.

## Local network
Some games offer local multiplayer. iOS asks for local network permission before a game can find other players on your network. Empo itself does not use the local network.

## Network access
Empo makes two kinds of network requests. Neither carries personal data.
- Update check: builds installed outside the App Store ask GitHub for the latest release version, so Settings can tell you when an update exists. App Store builds do not check.
- Certificate refresh: about once a week, Empo downloads the current Mozilla certificate bundle from curl.se. Games use this bundle for their secure connections.

These are plain web requests. The servers see your IP address, as with any web request. Empo sends no identifiers, no device data, and no usage data.

Some RPG Maker games use a built-in HTTP module to reach remote servers. The game controls this traffic, not Empo.

## Third-party libraries
Empo uses open-source libraries (SDL2, FreeType, libarchive, and others) to run games. A full list with license texts is available in Settings > Open-source licenses. None of these libraries collect or transmit user data as configured in Empo.

## Children's privacy
Empo does not collect any data from anyone, including children under 13.

## Changes to this policy
If this policy changes, the updated version will be posted at the same URL with a new "Last updated" date.

## Contact
If you have questions, open an issue at [https://github.com/mateo-m/empo-app/issues](https://github.com/mateo-m/empo-app/issues).
