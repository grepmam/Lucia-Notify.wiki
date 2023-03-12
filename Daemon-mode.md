***User**: All very nice, but I don't like having to start the script every time I turn on the computer. Is there any way to avoid that?*

*Yes, with this mode you can forget about such problems. I'll show you how.*

First you have to set the variables of the **.env** file to your liking, only those with the LUCIA prefix:

```
# Notify for user bugs

LUCIA_USER_OPTION=true
LUCIA_USERNAME=lbellucci

# Notify for bugs

LUCIA_BUGS_OPTION=false
LUCIA_BUGS=31112,42211

# Notify for bug

LUCIA_BUG_OPTION=false
LUCIA_BUG_ID=17116

# General

LUCIA_TIME=20
LUCIA_SOUND=true
LUCIA_NOBANNER=true
LUCIA_NOGREETING=true
LUCIA_VOICE=true
LUCIA_LANG=en
```

As a recommendation, just change the username.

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