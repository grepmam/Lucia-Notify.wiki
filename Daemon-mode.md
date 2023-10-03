***User**: All very nice, but I don't like having to start the script every time I turn on the computer. Is there any way to avoid that?*

*Yes, with this mode you can forget about such problems. I'll show you how.*

### Configure manually

Inside the **systemd directory** of the **Lucia repository**, you will find the .service files to copy to **~/.config/systemd/user/** folder:

```bash
cp --force systemd/* $HOME/.config/systemd/user/
```

In case the above directory does not exist, create it:

```bash
mkdir --parents $HOME/.config/systemd/user/
```

Add the path of the corresponding script where it was installed on the line "**ExecStart=**" :

```bash
systemctl --user edit --full x_start
systemctl --user edit --full lucia
```

We let Systemd know that the services are there:

```bash
systemctl --user daemon-reload
```
We enable them to run after boot:

```bash
systemctl --user enable x_start
systemctl --user enable lucia
```

We start the service:

```bash
systemctl --user start lucia
```

In this case there is no need to start x_start because session X is already running.