## Working with the Zentral configuration and setup

In **docker-compose** based setups:

To change the `zentral` configuration, edit files in `/home/zentral/conf` on the server. Mainly you may edit the following:

- `base.json` - edit here for the main configuration like adding actions, integrations, etc. 
- `contacts.json` edit here for contacts of admins, admin-groups to notify via email, SMS
- `nginx/conf.d/zentral.conf` edit here for nginx based settings
- `tls` in this directory exchange certificate files with your own full chain of 3rd party signed TLS/SSL certs

When you are done with editing, go to `/home/zentral/zentral` dir (where `docker-compose.yml` file is located) and restart the updated services with `docker-compose` .

## Commands for docker-compose

To start everything :

```bash
docker-compose up -d
```

You need a superuser to sign in and administrate Zentral. To create one:

```bash

docker-compose run --rm web createuser henry henry@example.com --superuser                                
DB connection OK
Operations to perform:
  Apply all migrations: accounts, auth, contenttypes, inventory, munki, osquery, probes, sessions
Running migrations:
  No migrations to apply.
DB migration OK
Launch known command "createuser"
Superuser henry henry@example.org created
Password reset: https://zentral/accounts/reset/MQ/4go-77c51de3e4407t0da01f/
>>> elapsed time 0m26s
```                                                       

For a complete restart of `zentral` :

```bash
docker-compose restart web workers
```

To update zentral:

```bash
git pull && docker-compose up -d --no-deps web workers
```

List containers:

```bash
docker-compose ps
```

Follow web logs:

```bash
docker-compose logs -f web
```

Follow nginx logs:

```bash
docker-compose logs -f nginx
```

Follow workers logs:

```
docker-compose logs -f workers
```
