## Deploy Zentral locally with Docker for Mac

Zentral can quickly run on a Mac with use of `docker-compose` and Docker For Mac.


#### Requirements:
- macOS 10.11 or 10.12 
- Docker for Mac installed and started.

#### Prepare (in case you run Docker for Mac):

Edit /etc/hosts entry (in case you run Docker for Mac)

```
cat /etc/hosts
##
# Host Database
#
# localhost is used to configure the loopback interface
# when the system is booting.  Do not change this entry.
##
127.0.0.1	localhost zentral
255.255.255.255	broadcasthost
::1             localhost
```

#### Setup:
Run Zentral via `docker-compose`, a setup in simple steps:

1) Open the terminal and `cd` to your favourite directory. i.e. `/Users/Shared`, next download the source

```
git clone https://github.com/zentralopensource/zentral
```

2) Move into the `zentral` directory 

```
cd zentral
```

3) Start install with the docker compose command

```
docker-compose up -d
```

4) Create the superuser to login to Zentral

```
docker-compose run --rm web createuser henry henry@example.com --superuser
```

5) Copy the link, open link in browser, set your password

```
Password reset: https://zentral/accounts/reset/MQ/4k7-6eef7166b02df6c6b881/
```

6) login to Zentral

next step would be to enroll a machine...

----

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
