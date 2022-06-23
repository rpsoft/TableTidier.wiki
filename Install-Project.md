**Clone Project**

Go to project's folder and clone it:

```bash
git clone https://github.com/rpsoft/TableTidier.git
```

**Install Node Dependencies**

```bash
# Install Server Dependencies
cd TableTidier/Server
npm i

# Install UI Dependencies
cd ../UI
npm i
```

**Create Folders for Tables**

```bash
# Use Project_Folder/Server/config_example.json as template
cp Server
mkdir HTML_TABLES HTML_TABLES_OVERRIDE HTML_TABLES_DELETED
```

**Configure Project**

Project uses a config file at `Project_Folder/Server/config.json`.<br>
Create `Project_Folder/Server/config.json` or using `Project_Folder/Server/config_example.json)` as template.

```bash
# Using Project_Folder/Server/config_example.json as template
cp config_example.json config.json
```

Edit `config.json`

```json
{
  "system_path": "/PATH_TO_TABLETIDIER/TableTidier/",
  "tables_folder": "HTML_TABLES",
  "tables_folder_override": "HTML_TABLES_OVERRIDE",
  "tables_folder_deleted": "HTML_TABLES_DELETED",
  "api_base_url": "/api",
  "api_port": 6541,
  "api_host" : "localhost",
  "ui_port": 7531,
  "ui_host": "localhost",
  "db" : {
    "user": "admin",
    "password": "PASSWORD",
    "host": "EXAMPLE.co.uk",
    "port": 5432,
    "database": "ihw_annotator",
    "filename": "./dev.db"
  },
  "hashSecret": "something here",
  "jwt": {
    "SESSION_TOKEN_EXPIRATION_TIME": "16m",
    "SESSION_TOKEN_REFRESH_TIME": 900000
  }
}
```

- **system_path**, project path.
- **tables_folder, tables_folder_override** and **tables_folder_deleted**, where the tables are stored.
- **api_base_url, api_port** and **api_host**, api sever config.
- **ui_port** and **ui_host**, ui server config.
- Data Base config:
  - PostgresSQL
     - **user, password, host, port** and **database**, PostgresSQL server configuration.
  - SQLite
     - **filename**, SQLite database file.
- **jwt** (Json Web Token)
  - **SESSION_TOKEN_EXPIRATION_TIME**, expiration time in minutes.
  - **SESSION_TOKEN_REFRESH_TIME**, refresh time in milliseconds. This value has to be minor than expiration time to give time to refresh token.

**Build**

The build process will generate `Project_Folder/Server/build` for API Server 

```bash
# Gulp will generate `Project_Folder/Server/build` folder
cp Server
npm run gulpWatch
```

**Run**

In order to run the project, we need to run api server and ui serve at the same time:

```bash
# API Server
cd Server
node build/index.js
```

```bash
# UI
cd UI
# Run for development
API_DOMAIN=localhost API_PORT=6541 API_BASE=/api UI_DOMAIN=localhost UI_PORT=7531 node server

# Run for production
NODE_ENV=production API_DOMAIN=localhost API_PORT=6541 API_BASE=/api UI_DOMAIN=localhost UI_PORT=7531 node server
```
