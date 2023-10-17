If you're having issues with **Lucia Notify**, here are the following steps you can take in order to check if everything is correctly set up on your side:

### Make sure you have a notification manager installed

Some desktop environments already have one so they cannot be replaced. However, if you don't already have one, you can use notification-daemon.

To install it on Debian-based systems, all you need to do is:

```bash
sudo apt-get install -y notification-daemon
```

### Make sure the notification manager is associated with a service

Check that the service is created. If not, create this file in the following path:

```
/usr/share/dbus-1/services/org.freedesktop.Notifications.service
```
Then copy and paste this:

```
[D-BUS Service]
Name=org.freedesktop.Notifications
Exec=/usr/lib/notification-daemon/notification-daemon
```
*Note: this will depend on the path of your notification manager, in my case I'll use notification-daemon.*

### Very short notification time

As we mentioned in [Other features](https://github.com/grepmam/Lucia-Notify/wiki/Other-features#notification-timer), depending on the desktop environment you have, the "--notify-timeout" option may not work. However, we can show you an example of how to fix it in Mint21 with Cinnamon:

![imagen](https://github.com/grepmam/Lucia-Notify/assets/53095207/6d722cfc-257f-4dd7-b8fe-25fa6c534cbb)


### References

https://wiki.archlinux.org/title/Desktop_notifications