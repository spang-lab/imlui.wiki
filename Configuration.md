## IMLUI_CONFIG_FILE

All configuration options for imlui live in a single yaml configuration file, called `IMLUI_CONFIG_FILE`. It's path is determined as follows:

`IMLUI_CONFIG_FILE` =

1. `${config-file}` if parameter `config_file` of function [serve_web_app](https://github.com/toscm/imlui/blob/main/R/000_serve_web_app.R) was specified and is not `NULL`.
2. `${IMLUI_CONFIG_FILE}`  if environment variable `IMLUI_CONFIG_FILE` exists and is not empty, else
3. `${IMLUI_CONFIG_DIR}/imlui_config.yml` (see [[Configuration#IMLUI_CONFIG_DIR]] for details of how `IMLUI_CONFIG_DIR` is calculated)

If multiple config files exist, only the first one is used. If no config file exists, `<IMLUI_PACKAGE_DIR>/assets/yml/imlui_config.yml` is copied to `<IMLUI_CONFIG_DIR>` and that path is used.

## IMLUI_CONFIG_DIR

The path of `IMLUI_CONFIG_DIR` is determined as follows:

`IMLUI_CONFIG_DIR` =

1. `${config-dir}` if parameter `config_dir` of function [serve_web_app](https://github.com/toscm/imlui/blob/main/R/000_serve_web_app.R) was specified and is not `NULL`,
2. `${IMLUI_CONFIG_DIR>}` if environment variable `IMLUI_CONFIG_DIR` exists and is not empty, else
3. `${XDG_CONFIG_HOME}/imlui` if environment variable `XDG_CONFIG_HOME` exists and is not empty, else
4. `${HOME}/.config/imlui` if environment variable `HOME` exists and is not empty, else
5. `${USERPROFILE}/.config/imlui`if environment variable `USERPROFILE` exists and is not empty, else
6. `${current-working-directory}`

## IMLUI_CACHE_DIR

This folder is used by imlui to store temporary files, such as images displayed to the user. It's path is determined as follows:

🛠️TODO

## IMLUI_PACKAGE_DIR

The path of `IMLUI_PACKAGE_DIR` depends on the system defaults and parameters handed over to `devtools::install()` / `install.packages()` during [[Installation]].

🛠️TODO

## IMLUI_DATA_DIR

🛠️TODO
