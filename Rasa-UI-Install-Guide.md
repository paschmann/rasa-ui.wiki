This guide is a installation guide for Ubuntu 16.04

**Initial Steps**

Open terminal and run the following commands:

```bash
sudo su
```

```bash
apt-get update
```

**PostgreSQL Install**

[PostgreSQL](https://www.postgresql.org/) - Used for storing training data (entities, intents, synonyms, etc.)

```bash
apt-get install postgresql postgresql-contrib
```

Switch to the postgres user

```bash
exit
```

```bash
sudo -i -u postgres
```

```bash
psql
```

```bash
postgres=# create database rasaui
```

```bash
postgres=# ALTER USER postgres PASSWORD 'xxxxxxxxxx';
```

```bash
postgres=# \q
```

Download the Schema and create the objects

```bash
wget https://raw.githubusercontent.com/paschmann/rasa-ui/master/resources/dbcreate.sql
```

```bash
psql
```

```bash
postgres=# \c rasaui
```

```bash
rasaui=# \i /app/postgrest/dbcreate.sql
```

[Postgrest](https://postgrest.com) - Provides a RESTful API for PostgreSQL db

[Follow this guide](https://postgrest.com/en/v0.4/install.html)

or ...

```bash
sudo su
```

```bash
cd /
```

```bash
mkdir app
```

```bash
cd app
```

```bash
mkdir postgrest
```

```bash
cd postgrest
```

```bash
wget https://github.com/begriffs/postgrest/releases/download/v0.4.1.0/postgrest-0.4.1.0-ubuntu.tar.xz
```

```bash
tar xf postgrest-0.4.1.0-ubuntu.tar.xz
```

```bash
./postgrest --help
``` To check install

```bash
rm postgrest-0.4.1.0-ubuntu.tar.xz
```

You will need to create a configuration file for postgres, to tell it which server and schema to use, along with the user.

Once you have, you can run the server:

```bash
./postgrest postgrest.conf
```

You should see "Listening on port xxxx"

[Node.js/npm](https://nodejs.org/en/) - Serves Rasa UI and acts as a middleware server for logging (to the PostgreSQL DB)

### Pre-install check

- Check your RASA NLU is up and running correctly ```e.g. curl -X GET http://localhost:5000/status```
- Check that PostgreSQL is running ```e.g. sudo service --status-all | grep postgres```
- Check that Postgrest is running, and the RASA UI schema is created ```e.g. curl -X GET http://localhost:4000/settings```
- Check nodejs is installed ```e.g. node -v```

### Installing

Please ensure prerequisites are fulfilled

Clone/download the Rasa UI repository

```bash
cd /app

git clone https://github.com/paschmann/rasaui.git
```
Step 1. Install the dependencies 

```bash
npm install
```

Step 2. Update your package.json file to include the IP Addresses of your postgrest and rasa servers.

Step 3. Update your web/src/app.js file to include the IP Addresses of your local middleware server and postgrest server

Step 4. Run HTTP server and middleware
```bash
npm start
```
