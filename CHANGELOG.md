# Changelog

A big update raises the second number, a small one the third.

## 1.1.0 - 2026-12-29
- The client now also runs on Minecraft 1.21.11, with the same mods, menus, themes, phone and calls as on 26.2.
- Each Minecraft version updates itself with its own jar, so a 1.21.11 client never gets the 26.2 jar and the other way round.
- On 1.21.11 the client's look for Sodium's settings also works next to Reese's Sodium Options.
- On 1.21.11 small buttons that other mods add to Options keep their size and get their own place in the menu layouts.

## 1.0.0 - 2026-12-29
- First release on GitHub.
- The client updates itself: new versions are downloaded in the main menu, with a window that shows the progress and what is new, and installed when you close the game. Settings > General > Updates turns it off.
- Updates are only accepted when they carry the signature of the client's maker and their checksum is right.
- New Black Hole theme, computed for this client. It is downloaded once before the first start, so the jar is much smaller.
- The fonts Aurebesh, Eisenkraft and Enchanting are gone, because they may not be passed on. Fonts installed on your computer can still be picked.
- Safer: messages only ever go to the client's own relay, the Minecraft sign-in is never passed on to another address, and the script for the music display is no longer kept as a file.
