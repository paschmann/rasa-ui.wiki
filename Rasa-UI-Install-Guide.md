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

Download the Schema and create the objects

```bash
wget https://raw.githubusercontent.com/paschmann/rasa-ui/master/resources/dbcreate.sql
```

```bash
psql
```

```bash
postgres=# create database rasaui;
```

```bash
postgres=# ALTER USER postgres PASSWORD 'xxxxxxxxxx';
```

```bash
postgres=# \c rasaui
```

```bash
rasaui=# \i dbcreate.sql
```

```bash
rasaui=# \q
```

[Node.js/npm](https://nodejs.org/en/) - Serves Rasa UI and acts as a middleware server for logging (to the PostgreSQL DB)

### Pre-install check

- Check your RASA NLU is up and running correctly ```e.g. curl -X GET http://localhost:5000/status```
- Check that PostgreSQL is running ```e.g. sudo service --status-all | grep postgres```
- Check nodejs is installed ```e.g. node -v```

### Installing

Please ensure prerequisites are fulfilled

Clone/download the Rasa UI repository

```bash
git clone https://github.com/paschmann/rasaui.git
```
Step 1. Install the dependencies 

```bash
cd rasaui
rasaui > npm install
cd web/src
rasaui > web > src > npm install
```

Step 2. Update your package.json file to include the IP Addresses of your rasa server and the connection string of your postgres instance.

Step 3. Optional: Update your web/src/app.js file to include the IP Addresses of your local middleware server (no need to change this if the front end and middleware server are running on the same instance)

Step 4. Run HTTP server and middleware
```bash
rasaui > npm start
```
