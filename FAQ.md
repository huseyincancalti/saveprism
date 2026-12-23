# FAQ

**Is SavePrism free, and does it upload my save?**
It is free and MIT-licensed, with no account. Saves are edited on your PC and never sent; the only network request is the version check to GitHub releases.

**Windows or macOS blocks the first start. What do I do?**
The builds are not code-signed. On Windows choose **More info → Run anyway**; on macOS open **System Settings → Privacy & Security** and press **Open Anyway**.

**Which systems does it run on?**
Windows 10 and 11, macOS (Intel and Apple silicon) and Linux (AppImage or `.deb`). It is tested by hand on Windows 11; Windows 10 should work but has not been tested, and the macOS and Linux builds are not yet tried on real machines.

**Why did my save open as read-only?**
SavePrism first writes the save back and compares every byte. If the result differs, it shows the file with a warning and does not let you edit it.

**Can I undo a change after saving?**
Yes. A backup is made before a file is overwritten, and **Backups** in the bottom bar puts an older copy back.

**Where are my backups and settings?**
On Windows, backups are in `%LOCALAPPDATA%\SavePrism\backups\`; uninstalling does not delete them. Other paths are listed in the [README](README.md#where-saveprism-keeps-things).

**My game or file is not recognised. What can I do?**
Press **Copy file report** and paste it into a [game request](https://github.com/huseyincancalti/saveprism/issues/new?template=game_support.yml). The report does not include the file or its path.

**Can I use it on online games?**
No. It is made for single-player saves of games you own; online games, anti-cheat and DRM are out of scope.
