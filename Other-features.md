### Simulate command

If you need to test what a notification would look like, you can use the **simulate** command:

```bash
lucia simulate 144324
```
The time it will take for the notification to appear is that of a real notification. If you want to change the time, see this [section](https://github.com/grepmam/Lucia-Notify/wiki/Other-features#false-timer).

### Sound

If you want the notification to be heard, the --sound flag can be used:

```bash
lucia bugs 17111 --sound
```

### Debug mode

In case something is wrong, you can use this mode:

```bash
lucia bugs 17111 --debug
```

### False timer

Due to the expensive work of querying the database every millisecond, there is a flag to set the time between queries. By default it is 30 seconds, but if you want a custom time:

```bash
lucia bugs 19011 --time 20
```

***Note**: The minimum time per query is 10 seconds.*

### Notification timer

You can now customize the notification expiration time:

```bash
lucia bugs 19011 --notify-timeout 45
```

**Notes**:
* _The minimum time is 10 seconds._
* _In some environments, their configurations may be prioritized more than those of third-party applications, therefore, this option may not work correctly. In case of problems, [click here](https://github.com/grepmam/Lucia-Notify/wiki/Troubleshooting#very-short-notification-time)._

### Voice Notification 

If you want Lucia to notify you by voice:

```bash
lucia user lbellucci --voice
```

### Change language

If you want another language:

```bash
lucia user lbelucci --lang es
```

Language availables:

* es (spanish)
* en (english - default)

### No greeting

If you want Lucia not to greet you, you can use:

```bash
lucia user lbelucci --no-greeting
```