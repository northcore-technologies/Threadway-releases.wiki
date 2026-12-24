# Terminal and Git

## Terminal

![The terminal](https://github.com/northcore-technologies/Threadway-releases/raw/main/images/terminal.png)

Press Ctrl+T to show the terminal, go to it, or hide it when you are in it. It runs PowerShell 7 if you have it, otherwise Windows PowerShell, with your own profile.

- When you go to another folder, the terminal goes there. When you type `cd`, the files follow.
- The terminal is only moved while it waits at an empty prompt.
- In the terminal every key belongs to PowerShell, so Delete and Ctrl+Z do nothing to your files.
- Ctrl+C copies selected text, and otherwise stops the command. Ctrl+V and the right mouse button paste. When text is selected, the right mouse button copies it instead. Copied files are pasted as their paths.
- Folders on servers and in archives are not followed.

## Git

![Git status](https://github.com/northcore-technologies/Threadway-releases/raw/main/images/git.png)

Turn on "Show Git status" in the settings. You need [Git for Windows](https://git-scm.com).

Files are shown as Modified, New, Added, Renamed, Deleted, Ignored or Conflict, and a folder shows whether something inside it has changed. The branch is at the bottom right.

A repository can contain settings that run commands on your computer. Threadway shows nothing for repositories whose own configuration defines filters or brings in configuration from elsewhere, and it never writes to a repository.
