You can import some information from an OJS journal into your Janeway install using the following method:

1. Setup a file called auth.json and inside it add the following:

```
{"username": "journal_manager_username", "password": "journal_manager_password"}
```

Our import system will use this to login to OJS and scrape information from the backend or to login and use our OJS plugin.

2. Before importing any articles we need to setup accounts for users, we can use the import_jms_user command for this. From janeway/src/ run:

```
python3 manage.py import_jms_users janeway_journal_code https://path.ofojs.journal/code/ ~/path/to/auth.json
```