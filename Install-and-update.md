# Install and update

## Install

1. Download `Threadway-x.y.z-Setup.exe` from [Releases](https://github.com/northcore-technologies/Threadway-releases/releases/latest).
2. Run it. It installs for you only, without administrator rights, and adds Threadway to the Start menu.

You need Windows 11 on a 64-bit Intel or AMD processor.

**Windows warns about an unknown publisher.** The installer is not signed yet. To check that you have the right file, compare its checksum with the one on the release page:

```powershell
Get-FileHash .\Threadway-x.y.z-Setup.exe
```

If they match, choose "More info" and then "Run anyway".

## Without installing

Unpack `Threadway-x.y.z-Portable.zip` and start `Threadway.exe`.

## Update

![A new version is available](https://github.com/northcore-technologies/Threadway-releases/raw/main/images/update.png)

Threadway asks GitHub whether there is a new version, when it starts and every fourth hour after that. A button in the sidebar tells you when there is one. If the sidebar is hidden, the button is at the top right. "Check for updates" in About looks at once.

1. Click the button and choose "Update and restart".
2. Threadway downloads what has changed, usually around ten megabytes.
3. If files are being copied, moved, deleted or unpacked in any Threadway window, it waits until that is done.
4. All Threadway windows close, and your tabs open again in the new version. Commands that run in the terminal are stopped. Windows that belong to another Threadway process do not come back.

Nothing is downloaded or installed until you choose to, and your settings stay. The portable version updates itself in the same way.

The question to GitHub contains nothing about you or your files. To turn it off, clear "Look for new versions automatically" in the settings.

If the update does not work, your version starts again and tells you. Restart the computer and try again, or download the new installer and run it.

## Open folders in Windows with Threadway

![The settings](https://github.com/northcore-technologies/Threadway-releases/raw/main/images/settings.png)

Choose "Open folders in Windows with Threadway" in the settings. It is off from the beginning, and needs the installed version.

- Folders and drives that you open from the desktop, the Start menu and other programs open in Threadway, and so does Win+E.
- "Show in folder" in other programs selects the file in Threadway.
- The Recycle Bin, the Control Panel, the windows where you choose files, and the File Explorer button on the taskbar still belong to Windows.
- Clear the choice to get File Explorer back. Removing Threadway also does that.

## Remove

Remove it under Installed apps in the Windows settings. Your settings stay in `%LOCALAPPDATA%\Threadway`. Delete that folder if you want them gone too. Passwords you have saved for servers are in the Credential Manager of Windows.
