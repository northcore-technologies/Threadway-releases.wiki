# Troubleshooting

## Known limits

- The names in the Type column are in the language of Windows.
- "Open in Terminal" is not available for folders on a server.
- Attachments dragged directly from programs such as Outlook cannot be dropped in Threadway.
- Files on a server cannot be dragged or copied from Threadway to other programs. Copy them to a folder on the computer first.
- Mechanical disks have not been measured, so there may be a better number of threads for them. Try a lower number in the settings.

## When something goes wrong

Errors that Threadway does not expect are written to:

```
%LOCALAPPDATA%\Threadway\errors.log
```

To start over with fresh settings, close Threadway and rename the file `settings.json` in the same folder.

## Report a problem

[Open an issue](https://github.com/northcore-technologies/Threadway-releases/issues) and tell us:

- the version, which is under About
- what you did, what happened, and what you expected
- what `errors.log` says, if there is something in it

Issues can be read by everyone. Take out names, paths and server addresses that you do not want to show.

![About Threadway](https://github.com/northcore-technologies/Threadway-releases/raw/main/images/about.png)
