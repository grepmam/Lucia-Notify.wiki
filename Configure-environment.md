In the main directory you will find a file called **.env.example**, you will have to rename it to **.env**:

```bash
mv .env.example .env
```

If you're going to run the program directly, just set the DATABASE prefixes:

```
DATABASE_NAME=
DATABASE_HOST=
DATABASE_PORT=
DATABASE_USER=
DATABASE_PASS=
```

If you want to run it as a daemon, you will have to configure the entire file.

_**Note**_: You can skip this step if you configured it using Ansible.