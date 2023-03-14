## Download

```bash
git clone https://github.com/E-ducativa/Lucia-Notify.git
cd Lucia-Notify/
```

## Install

### With Shell Script

To install, just run:

```bash 
./install
```

***Notes***: 

* This installer may contain errors.
* It will only install the application not the daemon. You will need to configure it [manually](https://github.com/grepmam/Lucia-Notify/wiki/Daemon-mode#configure-manually)
 if you don't have Ansible.

### With Ansible

You will have the advantage that everything will be automatic, you will only have to configure the **config_vars.yml** file to your liking and launch the following command:

```bash
ansible-playbook main.yml --ask-become-pass --tags lucia --extra-vars @config_vars.yml
```

***Note***: If you want the installation plus the daemon configuration, then you just have to delete **--tags lucia**.

## Use Lucia as a command

As an additional, if you want to run lucia as a command, add  this line in your shell configuration (in my case: Bash):

```bash
echo "export PATH=$PATH:/home/<your_user>/Lucia-Notify/scripts" >> ~/.bashrc
```
