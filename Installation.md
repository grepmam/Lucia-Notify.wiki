## Install

### With script

You're lucky there's a script that does the job for you, otherwise it would be quite heavy or maybe not as heavy. To install, just run:

```bash 
bash <(curl -sSL https://raw.githubusercontent.com/grepmam/Lucia-Notify/v2.0.0/installer)
```

**_Note_**: _The script contains the possibility of configuring Lucia and will also give you the possibility of creating SystemD services to run it every time the computer starts_.

### Manually 

Enable Universe repository for additional packages:

```bash 
sudo add-apt-repository universe
sudo apt-get update -y
```

Install dependencies:

```bash 
sudo apt-get install cpanminus libmysqlclient-dev libdbi-perl libdbd-mysql-perl git mpv notification-daemon -y
sudo cpanm Net::DBus Dotenv File::Which LWP::Simple JSON JSON::MaybeXS DateTime
```

We clone the Lucia repository in the desired directory. In my case it is in the root of my home user:

```bash
git clone https://github.com/grepmam/Lucia-Notify.git /home/<user>/Lucia-Notify
```

To use lucia from anywhere we must add it to the environment variables. We open our .bashrc with our favorite editor and add the following line:

```bash
export PATH=$PATH:$HOME/Lucia-Notify/bin
```

Ready! Lucia is now installed. You will have to [configure Lucia's DB](https://github.com/grepmam/Lucia-Notify/wiki/Configure-environment) to use it.