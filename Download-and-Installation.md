## Install 

### With Script

To install, just run:

```bash 
bash <(curl -sSL https://raw.githubusercontent.com/grepmam/Lucia-Notify/v2.0.0/installer)
```

***Notes***: 

* This installer may contain errors.
* It will only install the application not the daemon.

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
