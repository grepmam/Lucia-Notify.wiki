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

Modify the user in the templates. They will find it as "**\<user\>**":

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

We start the services;

```bash
systemctl --user start x_start
systemctl --user start lucia
```

### Configure with Ansible

```bash
cd ansible/
ansible-playbook main.yml --tags daemon
```

### Things to keep in mind

If you have changed the configuration after an install and a run, you will need to restart the service:

```bash
systemctl --user restart lucia
```