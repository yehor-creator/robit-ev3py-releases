# ROBIT EV3py

**English** · [Deutsch](README.de.md) · [Українська](README.uk.md)

**ROBIT EV3py** is an app for Windows and Mac for writing programs for
LEGO MINDSTORMS EV3 in Python and running them **on the brick itself** with the
stock LEGO firmware. No SD card and no firmware change are needed, and once a
program is uploaded the robot runs without a computer.

What's inside:

- **code editor** with tabs, search, context menus and help while you type:
  autocomplete, a function's parameters on hover, go to where a function is
  written (Ctrl/Cmd+click or F12), highlighting of every place a name appears;
- **compiler** to `.rbf`, the format the stock EV3 firmware runs;
- **upload and run** with one button over USB, Bluetooth or Wi-Fi;
- **live monitor**: motors, sensors, battery and your variables while the program runs;
- **simulator** to try programs without a robot;
- **projects with Git history** and GitHub sync: commit, push and pull,
  GitHub branches in the Source Control panel, help with conflicts;
- **clear errors**: an error message stays until you close it, and a lost
  connection to the brick is shown in Output with its reason;
- **themes**: Light, Dark, Vienna 1900 (black and gold in the style of the
  Vienna Secession) and the holiday themes Winter Night, Fir and Gold,
  Cozy Christmas. The status bar at the bottom takes the colors of the theme.

## Download

The latest version is always here: **[Releases → Latest](https://github.com/yehor-creator/robit-ev3py-releases/releases/latest)**.

Direct links to the files of the latest version:

| System | File |
| --- | --- |
| Windows 10/11 (installer) | [ROBIT-EV3py-Windows-x64-Setup.exe](https://github.com/yehor-creator/robit-ev3py-releases/releases/latest/download/ROBIT-EV3py-Windows-x64-Setup.exe) |
| Mac with Apple Silicon (DMG) | [ROBIT-EV3py-macOS-AppleSilicon.dmg](https://github.com/yehor-creator/robit-ev3py-releases/releases/latest/download/ROBIT-EV3py-macOS-AppleSilicon.dmg) |

Earlier versions: [all releases](https://github.com/yehor-creator/robit-ev3py-releases/releases).

## System requirements

**Windows**

- Windows 10 or 11, 64-bit (x64). Windows on ARM is not supported.
- Microsoft Edge **WebView2 Runtime**. Windows 11 and most up-to-date Windows 10
  PCs already have it. If the app does not open, install it from
  [Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/)
  (Evergreen Runtime).
- No Python installation needed: it is built into the app.

**Mac**

- A Mac with Apple Silicon (M1, M2, M3, M4, M5 or newer).
- Macs with Intel processors are not supported.

**Internet**

- The first start needs an internet connection (see
  [Privacy and availability](#privacy-and-availability)). After that the app
  and the robot work offline.

**Robot**

- LEGO MINDSTORMS EV3 with the stock LEGO firmware.
- A USB data cable, Bluetooth, or an EV3-compatible Wi-Fi adapter.

## Installing on Windows

1. Download `ROBIT-EV3py-Windows-x64-Setup.exe`.
2. Run it. No administrator rights are needed: the app is installed for your
   user only.
3. If a blue **"Windows protected your PC"** window (SmartScreen) appears, click
   **"More info"** and then **"Run anyway"**. See
   [Why Windows and macOS show a warning](#why-windows-and-macos-show-a-warning).
4. Go through the installer. Tick "Create a desktop shortcut" if you like.
5. The app appears in the Start menu, together with a **(simulator)** shortcut
   that opens it in simulator mode, without a robot.

Uninstall it in Settings → Apps. Your projects are kept.

## Installing on Mac

1. Download `ROBIT-EV3py-macOS-AppleSilicon.dmg`.
2. Double-click the DMG. A window opens with `ROBIT EV3py` and a shortcut to
   **Applications**.
3. Drag `ROBIT EV3py` onto **Applications**. Then eject the "ROBIT EV3py" disk
   in Finder's sidebar (the ⏏ button) and you can delete the DMG.
4. First start:
   - Open the app with a double-click. macOS says it cannot verify the
     developer. Click **"Done"** (not "Move to Trash").
   - Open **System Settings** → **Privacy & Security**, scroll down and click
     **"Open Anyway"** next to ROBIT EV3py.
   - Confirm with your Mac password and click **"Open"** once more.
   - On older macOS versions it is enough to right-click the app →
     **"Open"** → **"Open"**.
5. From then on the app opens normally.

If macOS says the app **"is damaged"** and should be moved to the Trash, open
Terminal and run (adjust the path if needed):

```bash
xattr -dr com.apple.quarantine "/Applications/ROBIT EV3py.app"
```

The app then opens.

## Why Windows and macOS show a warning

The app does not have a paid code-signing certificate from Microsoft or Apple
yet. That is why Windows SmartScreen and macOS Gatekeeper do not recognize the
author and show a warning. It does not mean the app contains a virus. Download
the files only from this repository's
[Releases](https://github.com/yehor-creator/robit-ev3py-releases/releases) page.

## First start and connecting the robot

- On the first start a Welcome page opens and the app creates a project called
  **My project**.
- **USB:** connect the EV3 with a cable that carries data (not a charge-only
  cable). No driver is needed.
- **Bluetooth (Windows):** first pair the EV3 in Windows settings, then choose
  its **outgoing** COM port in the app. The incoming COM port does not work.
- **Bluetooth (Mac):** pair the EV3 in the Mac's Bluetooth settings and choose
  the brick in the app.
- **Wi-Fi:** needs an EV3-compatible Wi-Fi adapter and the brick's address.
- Close other EV3 apps (for example LEGO MINDSTORMS) that may use the same port.
- The app remembers the last connection, so next time just click **Connect**.

Main shortcuts:

| Action | Windows | Mac |
| --- | --- | --- |
| Build | Ctrl+B | ⇧⌘B |
| Upload to the robot | Ctrl+D | Run menu |
| Upload and run | Ctrl+R | ⌘↵ |
| Stop | Ctrl+. | ⌘. |
| Command palette | Ctrl+Shift+P | ⇧⌘P |
| Quick open a file | Ctrl+P | ⌘P |
| Source Control (Git) | Ctrl+Shift+G | ⇧⌘G |
| Go to a function | F12 or Ctrl+click | F12 or ⌘+click |

## Where your files are

- **Projects** (programs and the `lib` library):
  - Windows: `Documents\EV3Py Projects\<project name>`
  - Mac: `Documents/EV3Py Projects/<project name>`

  Each project has its own Git history. You can copy and back up these
  folders like any other files.
- **Settings, logs and build output:** the `ev3py-studio` folder in your home
  folder (Windows: `%USERPROFILE%\ev3py-studio`, Mac: `~/ev3py-studio`).
- If the app does not start, look at `ev3py-studio\logs\startup.log`.
- Updating or uninstalling the app does not touch your projects.
- [Git](https://git-scm.com/) is optional, but history and GitHub need it. On
  Windows install Git for Windows.

## Working with GitHub

Each project is its own Git repository. In the **Source Control** panel
(Ctrl+Shift+G / ⇧⌘G) you can:

- save changes (commit) and look at the history;
- connect a GitHub repository (an address like `github.com/name/repository` is
  enough) and send or get changes (push and pull);
- continue on another computer: create a new project and pull from the same
  repository;
- see the project's branches, including the ones on GitHub;
- resolve a conflict: the panel lists the files to fix and offers
  **Abort merge**.

If something goes wrong (not signed in, no internet, repository not found),
Source Control shows a clear message together with Git's details. This needs
[Git](https://git-scm.com/) installed (Git for Windows on Windows).

## Privacy and availability

**Anonymous usage statistics (on by default).** On each start the app sends
one event to [Aptabase](https://aptabase.com): app version, operating system,
language, and the country Aptabase derives from the connection (it does not
keep the IP address). No names, files, programs or robot data are sent. The
Windows installer says so, and on Mac a notice appears on the first
start. Turn it off any time in *Settings → Workbench → Privacy*.

**Country check.** ROBIT EV3py is not available in Russia, Iran and Iraq. At
start the app looks up the country of its public IP address (api.country.is,
with ipapi.co as a fallback) and remembers the answer so it can work offline
later. That is why the first start needs the internet once.

## Updating

Download the new file from
[Releases → Latest](https://github.com/yehor-creator/robit-ev3py-releases/releases/latest)
and install it over the old version (on Mac, replace the app in Applications).
Your projects and settings are kept.

## Problems and questions

If something does not work, open an
[issue](https://github.com/yehor-creator/robit-ev3py-releases/issues) with your
system, the app version and what happened. Attach `startup.log` if the app
does not start.

---

This repository contains only the ready-to-download app. The source code is
kept elsewhere.
