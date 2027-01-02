# Battle Tank Masters: Defender of the Elements

A top-down tank battle game: defend your base, destroy enemy tanks,
collect perks, and clear 5 stages to win. Keyboard, game controller,
or touch screen.

This page is the game's public home: downloads, install steps, and bug
reports. (The source code is not public.)

## Play in your browser

**<https://play.jpgrms.com/battle-tank-masters/>**

No download needed. It plays in the browser on computers, tablets and
phones (hold phones sideways), with the keyboard, a game controller or
touch controls. Your scores and key bindings are saved in that browser
on that device.

- **Install it as an app (optional):** in Chrome or Edge, use the
  install button in the address bar or the browser menu; on Android,
  menu → **Install app** or **Add to Home screen**; on iPhone/iPad,
  **Share → Add to Home Screen**. Once installed it also plays offline,
  and it updates itself.
- **iPhone/iPad:** Safari deletes a website's saved data after 7 days
  without a visit. To keep your scores, add the game to your Home
  Screen.

The browser version and the Windows and Linux downloads below are the
same game with the same version number (shown in the bottom-right
corner). Other systems - 32-bit computers, RISC-V, BSD, ChromeOS, macOS -
play in the browser.

## Install on Windows or Linux

### Windows 10 / 11 (64-bit PC or ARM PC)
1. Open the [latest release](https://github.com/jpgrmsandoval/battle-tank-masters-releases/releases/latest)
   and download `BattleTankMasters-Setup-<version>.exe`.
2. Run it. It installs for your Windows account only, so no administrator
   password is needed.
3. If Windows shows **"Windows protected your PC"**, click **More info**,
   then **Run anyway**. (The installer isn't code-signed yet.)

One installer covers both kinds of PC and installs the right program for
yours.

Start the game from the Start menu. To update, install a newer release
over it. To remove it, use **Settings → Apps**. Your scores and key
bindings are kept in `%APPDATA%\Battle Tank Masters`, and upgrading or
uninstalling never touches them.

### Linux (64-bit PC or 64-bit ARM)
Do the one-time setup for your system at <https://packages.jpgrms.com>,
then install the game with your system's own tool:
```bash
sudo apt install battle-tank-masters      # Ubuntu 22.04+ / Debian 12+
sudo dnf install battle-tank-masters      # Fedora
sudo zypper install battle-tank-masters   # openSUSE
```
or, on any Linux with Flatpak:
```bash
flatpak install https://packages.jpgrms.com/flatpak/com.jpgrms.BattleTankMasters.flatpakref
```
Updates come with your normal system updates. Your scores and key
bindings are kept in `~/.local/share/battle-tank-masters/` (Flatpak:
`~/.var/app/com.jpgrms.BattleTankMasters/data/battle-tank-masters/`).

### Linux without installing (AppImage)
1. From the [latest release](https://github.com/jpgrmsandoval/battle-tank-masters-releases/releases/latest), download
   `BattleTankMasters-<version>-x86_64.AppImage` (64-bit PC) or
   `BattleTankMasters-<version>-aarch64.AppImage` (ARM).
2. Allow it to run as a program (the file's **Properties**, or
   `chmod +x BattleTankMasters-*.AppImage`), then open it.

AppImageUpdate or Gear Lever can update it in place. It uses your
computer's own fonts: install Liberation Mono for the intended look.

## Report a bug

Use **[Issues → New issue](https://github.com/jpgrmsandoval/battle-tank-masters-releases/issues/new/choose)**
(a free GitHub account is needed). Bug reports from Windows and Linux
are both welcome here.

## License

Copyright (c) 2026-2027 jpgrms. All rights reserved.

THIS SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
OR IMPLIED. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY CLAIM, DAMAGES
OR OTHER LIABILITY ARISING FROM ITS USE.

The Windows and Linux versions include third-party software under its
own licenses; see `THIRD-PARTY-NOTICES.txt` in the installation folder
(Windows) or installed with the game's documentation or licenses (Linux).
