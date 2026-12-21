# Servers

Threadway connects to servers with SFTP, which comes with SSH.

![A server](https://github.com/northcore-technologies/Threadway-releases/raw/main/images/server.png)

## Connect

Choose "Connect to a server…" under Servers in the sidebar, or type an address in the address bar:

```
sftp://user@server/folder
sftp://user@server:2222/
```

- **The first time** you see the fingerprint of the server and are asked if you trust it. If it changes later, you are warned before any password is sent.
- **SSH keys** are tried first: `id_ed25519`, `id_ecdsa` and `id_rsa` in the `.ssh` folder of your user folder. The SSH agent and the `config` file are not used.
- **Passwords** are saved only if you ask for it, in the Credential Manager of Windows.
- Right-click a server and choose "Edit server…" to give it a name of your own or choose which folder opens first.

![The question about a new server](https://github.com/northcore-technologies/Threadway-releases/raw/main/images/server-trust.png)

## Work with files

- Copy, move, rename and delete as usual. Deleting on a server is always for good, so Threadway always asks.
- **Open a file** by double-clicking it. Each time you save, it goes back to the server. If somebody else has changed it meanwhile, you are asked before your version replaces theirs.
- Keep Threadway running while you edit. Changes are not sent when it is closed.
- The server does not tell when somebody else changes something. Press F5 to read the folder again.

> [!WARNING]
> A file that is a link, or that somebody else owns, is written over in place. If the connection is lost in the middle of saving such a file, the file on the server can be incomplete. Your version stays on the computer, so save it again.

## Permissions

![Permissions](https://github.com/northcore-technologies/Threadway-releases/raw/main/images/permissions.png)

Right-click and choose "Permissions…". Use the check boxes or a number such as 750. A folder can be changed together with everything in it.
