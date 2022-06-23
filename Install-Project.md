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

**Create Folder Tables**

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

