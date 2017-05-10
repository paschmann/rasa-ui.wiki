This guide is a installation guide for Ubuntu 16.04

** Initial Steps**

Open terminal and run the following commands:

```sudo apt-get update```

**PostgreSQL Install**

[PostgreSQL](https://www.postgresql.org/) - Used for storing training data (entities, intents, synonyms, etc.)

```sudo apt-get install postgresql postgresql-contrib```

You will need to create a new user:

```createuser --interactive```

[Postgrest](https://postgrest.com) - Provides a RESTful API for PostgreSQL db

[Follow this guide](https://postgrest.com/en/v0.4/install.html)


[Node.js/npm](https://nodejs.org/en/) - Serves Rasa UI and acts as a middleware server for logging (to the PostgreSQL DB)

### Pre-install check

- Check your RASA NLU is up and running correctly ```e.g. curl -X GET http://localhost:5000/status```
- Check that PostgreSQL is running ```e.g. sudo service --status-all | grep postgres```
- Check that Postgrest is running, and the RASA UI schema is created ```e.g. curl -X GET http://localhost:4000/settings```
- Check nodejs is installed ```e.g. node -v```

### Installing

Please ensure prerequisites are fulfilled

Clone/download the Rasa UI repository

```
git clone https://github.com/paschmann/rasaui.git
```
Step 1. Install the dependencies 

```npm install```

Step 2. Create necessary SQL objects

```sql ```

Step 3. Update your package.json file to include the IP Addresses of your postgrest and rasa servers.
Step 4. Update your web/src/app.js file to include the IP Addresses of your local middleware server and postgrest server

Step 5. run ```npm start```
