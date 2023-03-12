There are three ways to notify you. You can't all at once. In case you need to do that, you will need to launch three instances.

### Notify for one bug

To report a bug by id:

```bash
lucia --bugid 32122
```

### Notify for user bugs

To report all bugs for a user:

```bash
lucia --user lbellucci
```

***Note:** If a bugzilla user is added to the CC list, they will automatically be informed.*

### Notify for bugs

To report specific bugs:

```bash
lucia --bugs '12332,31542'
```