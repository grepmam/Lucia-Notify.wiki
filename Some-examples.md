Notify bugs per user with notification sound and debug mode:

```bash
lucia -u lbellucci -s -d 
```

Notify for specific bugs with notification sound, db query time of fifteen seconds and debug mode:

```bash
lucia --bugs '18111,10999' --sound --time 15 --debug
```

Notify for a bug with spanish language and voice:

```
lucia --bugid 17666 --lang es --voice
```