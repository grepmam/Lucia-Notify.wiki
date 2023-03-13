If you want to change some of the notifier messages, just head over to translates/lexicon.json and start editing according to your language:

```json
"TEXT_TESTING_HEADER": {
    "es": "Hola! Soy la hermana Lucía",
    "en": "Hello! I am sister Lucia"
},
```

to

```json
"TEXT_TESTING_HEADER": {
    "es": "Hola! Soy la hermana Lucía",
    "en": "Hello world! This is notification test."
},
```

There are some raw messages that it is recommended not to modify, unless you know what you are doing:

```json
"TEXT_GREETING_NOTIFY_HEADER": {
    "es": "Bienvenido %s! Soy la hermana Lucía.",
    "en": "Welcome %s! I'm sister Lucia."
},
```