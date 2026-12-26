# Battle Tank Masters: Defender of the Elements

A top-down tank battle game: defend your base, destroy enemy tanks,
collect perks, and clear 5 stages to win. Keyboard or game controller.

This page is the game's public home: downloads, install steps, and bug
reports. (The source code is not public.)

## Install

### Windows 10 / 11
1. Open the [latest release](https://github.com/jpgrmsandoval/battle-tank-masters-releases/releases/latest)
   and download `BattleTankMasters-Setup-<version>.exe`.
2. Run it. It installs for your Windows account only, so no administrator
   password is needed.
3. If Windows shows **"Windows protected your PC"**, click **More info**,
   then **Run anyway**. (The installer isn't code-signed yet.)

Start the game from the Start menu. To update, install a newer release
over it. To remove it, use **Settings → Apps**. Your scores and key
bindings are kept in `%APPDATA%\Battle Tank Masters`, and upgrading or
uninstalling never touches them.

### Linux (Ubuntu 22.04+ / Debian 12+ and distributions based on them)
Follow the one-time setup at <https://jpgrmsandoval.github.io/apt>, then:
```bash
sudo apt install battle-tank-masters
```
Updates come with your normal `sudo apt update && sudo apt upgrade`.

## Report a bug

Use **[Issues → New issue](https://github.com/jpgrmsandoval/battle-tank-masters-releases/issues/new/choose)**
(a free GitHub account is needed). Bug reports from Windows and Linux
are both welcome here.

## License

Copyright (c) 2026 jpgrms. All rights reserved.

THIS SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
OR IMPLIED. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY CLAIM, DAMAGES
OR OTHER LIABILITY ARISING FROM ITS USE.

The Windows version includes third-party software under its own
licenses; see `THIRD-PARTY-NOTICES.txt` in the installation folder.
