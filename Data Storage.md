# Process State (RAM)

The IMLUI backend consists of a HTTPUV webserver that talks with a single R process. Whenever a user visits the IMLUI website the following (roughly) happens:

1. The HTTPUV webserver returns an HTML page with no visible content, but some javascript code that gets executed by the user's browser
2. The javascript code makes the user's browser establish a Websocket connection with the HTTPUV webserver
3. The HTTPUV webserver sends information about that new connection to the R process and depending on the R response from the R process, sends further instructions to the browser (e.g. to display some figures)

This whole procedure is explained in detail in [Connect to Web App]. The relevant part for this chapter is the following: the R process that is responsible for the communication with every user, runs continuously in the background and keeps information about each connection (called *session* in the following) as well as some session-independent information, e.g. the number of currently open sessions, recently accessed datasets, etc. The session-independent information (hereafter called process information) is stored in object `penv`, which gets initialized only once when the R process is started. The session information is stored in an object `ses`, which is initialized once for each new session. Both, `penv` and `ses` are described in the following subsections.

## penv

Object `penv` is used by [R] to store process wide states. It is of type `environment` and gets initialized during package loading in function `.onLoad()`. It contains the following elements:

### penv$datasets

Object of type `list`, class `c("cache_mem", "cachem")`. Used only be by function `getdata()`.

### penv$db

Object of type `list` class `DB` used for interacting with [Database]. Initialized in function `init_server_data()`.

### penv$sctr

Object of type `integer`, class `integer` used for counting and identifying currently active session.

### penv$imlui_config

🛠️TODO

## ses

* Type: `environment`.
* Name: Session environment.
* Description: Contains all data specific for a single user session. Initialized in `server()` by calling `init_server_data()`. Updated by almost every other function during a user session. For details see below.

### ses$input

*reactiveValues*. Populated by `shiny::runApp` based on messages from browser via websocket and passed as readonly object to `server`.

- `dim`: *2 dimensional numeric vector*. Contains width and height of HTML body.

### ses$output

*reactiveValues object*. Populated by `server` and passed as readonly object to `shiny::runApp` where it (potentially) triggers messages via websocket to browser.

### ses$session

*ShinySession object*. Populated by `shiny::runApp` based on messages from browser via websocket and passed as readonly object to `server`.

- `clientData`: *reactiveValues object*.
- `token`: randomly generated token of length 32, that is guaranteed to be unique for each session

### ses$const

*list*. Values constant for a single session, like `url_hostname`, `url_port` determined at runtime after server has started.

### ses$rv

*reactiveValues object*.

- `user`: *list of strings*. Elements are:
  - `id`:
  - `group_ids`:
  - `display_name`:
  - `github_id`:
  - `avatar_url`:
  - `password`:
  - `gitlab_id`:
  - `google_id`:
  - `spanglab_gitlab_id`:
  - `spanglab_auth_id`:
- `db`: *list of dataframes*. Each dataframe corresponds to a table in imlui_DB.

### ses$r

*list of reactives and other lists*.

- `model`: *list*.
  - `ids`: *reactive*. Returns a vector of all model IDs from imlui_DB for which the current user has access.
  - `symbols`: *reactive*. Returns a vector of all model symbols from imlui_DB for which the current user has access.
  - `displaynames`: *reactive*. Returns a vector of all model displaynames from imlui_DB for which the current user has access. The vector names are set to `ses$r$model$symbols()`.
  - `pkgs`: *reactive*. Returns a vector of all model pkgs from imlui_DB for which the current user has access. The vector names are set to `ses$r$model$symbols()`.
  - `params`: *list* __TODO: remove and use `pkg$datasets` for caching instead__
    - `<model_symbol_1>`: *reactive*.
    - `<model_symbol_2>`: *reactive*.
    - ...
  - `features`: *list* __TODO: remove and use `pkg$datasets` for caching instead__
    - `<model_symbol_1>`: *reactive*.
    - `<model_symbol_2>`: *reactive*.
    - ...
  - `symbols_list`: *reactive*.
  - `params_list`: *reactive*.
  - `features_list`: *reactive*.
- `dataset`: *list*
  - ...
- `size`: *list*
  - ...

# App Data (Database)

Imlui uses a relational database system for storing all information except raw datasets, which are stored in folder [IMLUI_DATA_DIR]. Supported database types are [PostgreSQL](https://www.postgresql.org/) (recommended for multi user instances) and [SQLite](https://www.sqlite.org/index.html) (default for local usage). The corresponding database type, hostname, port, username and password must be specified in file [IMLUI_CONFIG_FILE], section `database`. If no `database` configuration is specified, a new SQLite database is created at `IMLUI_DATA_DIR/imlui_database.sqlite`. For details see section [Configuration]. The used database tables are described in the following subsections.

🛠️TODO

# Persistent Data (ROM)

Currently, IMLUI does not use the local file system to store data. The only files used by IMLUI are the configuration files described in section [Configuration].
