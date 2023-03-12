### Testing

You can test how the notification looks or if it is ok:

```bash
lucia --testing
```

### Sound

If you want the notification to be heard, the --sound flag can be used:

```bash
lucia --bugid 17111 --sound
```

### Debug mode

In case something is wrong, you can use this mode:

```bash
lucia --bugid 17111 --debug
```

### False timer

Due to the expensive work of querying the database every millisecond, there is a flag to set the time between queries. By default it is 30 seconds, but if you want a custom time:

```bash
lucia --bugid 19011 --time 20
```

***Note**: The minimum time per query is 10 seconds.*

### Voice Notification 

If you want Lucia to notify you by voice:

```bash
lucia --user lbellucci --voice
```

### Change language

If you want another language:

```bash
lucia --user lbelucci --lang es
```

Language availables:

* es (spanish)
* en (english - default)
