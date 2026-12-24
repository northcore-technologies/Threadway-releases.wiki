# Zip and 7z

![Inside a zip file](https://github.com/northcore-technologies/Threadway-releases/raw/main/images/archive.png)

Double-click a zip or 7z file to look inside, as if it were a folder. Search works there too.

## Unpack

- **Everything:** right-click the archive and choose "Extract to a folder". The new folder gets the name of the archive.
- **Some of it:** drag files out, or copy and paste them.

![Extract to a folder](https://github.com/northcore-technologies/Threadway-releases/raw/main/images/extract-menu.png)

Several threads are used, except for solid 7z files. They have to be read from the start in one go, and that is the default in 7-Zip.

## Good to know

- Archives can only be read. Threadway cannot create or change them.
- A file you open from an archive is a read-only copy. Save it somewhere else if you change it.
- Encrypted archives cannot be opened yet.
- Names that would end up outside the folder are never unpacked. Threadway tells you when an archive has names that Windows cannot show.

## Disc images

Right-click an iso or img file and choose "Mount". It opens as a drive of its own. Right-click the drive in the sidebar or under This PC and choose "Eject" when you are done. The drive also goes away when the computer restarts.
