[PostgreSQL](https://www.postgresql.org/) - Used for storing training data (entities, intents, synonyms, etc.)

[Postgrest](https://postgrest.com) - Provides a RESTful API for PostgreSQL db

[Node.js/npm](https://nodejs.org/en/) - Serves Rasa UI and acts as a middleware server for logging (to the PostgreSQL DB)


### Installing

Please ensure prerequisites are fulfilled

Clone/download the Rasa UI repository

```
git clone https://github.com/paschmann/rasaui.git
```

Update your package.json file to include the IP Addresses of your postgrest and rasa servers.
Update your app.js file to include the IP Addresses of your local middleware server and postgrest server
