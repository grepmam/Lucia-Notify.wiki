## Download

```bash
git clone -b v1.1.1 https://github.com/E-ducativa/Lucia-Notify.git
cd Lucia-Notify/
```

## Install

### With Shell Script

To install, just run:

```bash 
./install
```

***Note***: This installer may contain errors.


### With Ansible

```bash
cd ansible/
ansible-playbook main.yml --ask-become-pass --tags lucia
```

***Note***: If you want the installation plus the daemon configuration, then you just have to delete **--tags lucia** but first you have to configure the .env file.

## Use Lucia as a command

As an additional, if you want to run lucia as a command, add  this line in your shell configuration (in my case: Bash):

```bash
echo "export PATH=$PATH:/home/<your_user>/Lucia-Notify/scripts" >> ~/.bashrc
```
