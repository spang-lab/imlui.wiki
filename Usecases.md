# Start the web app

## Preconditions

none

## Required steps

* [Root-User-R] connects to [Host-Machine]
* [Root-User-R] creates and/or configures [Config-File]
* [Root-User-R] starts [R]
* [Root-User-R] calls either `devtools::load_all()` or `library(imlui)` from [R] to load package `imlui`
* [R] calls function `.onLoad`, which initializes [[State#penv]]
* [Root-User-R] calls `serve_web_app()`
* [R] calls function `shiny::runApp(web_app())`
    * [R] stores content of [Config-File] in [[State#penv$imlui_config]]
    * [R] stores connection to [Database] in [[State#penv$db]]
    * [R] initializes session counter [[State#penv$sctr]]
    * [R] creates [Socket]
    * [R] starts [HTTPUV]
    * CONCURRENT:
      * [R] connects to [Socket] and starts listening for message
      * [HTTPUV] creates [Web-Socket] and starts listening for messages
      * [HTTPUV] connects to the [Socket] and starts listening for message

At this point both, [R] and [HTTPUV] remain in an endless loop until an event occurs, e.g., a [Browser-B] connects to [Web-Socket] and pushes a message to [Web-Socket].

## Test scenarios

Try every combination of A and B, where

* A is one of:
  * Correct existing config file
  * Faulty existing config file
  * Missing config file
* B is one of:
  * correctly pre-filled database
  * faulty pre-filled database
  * empty database
  * missing database

# Connect to Web App

## Preconditions

* App is started (as described in usecase [[#Start the web app]])

## Required steps

* [User-U] enters the IP address or the domain name of the imlui website in the address bar of [Browser-B]
* [Browser-B] sends HTTP GET request `web_app_html=?` to [HTTPUV]
* [HTTPUV] pushes message `ui=?` into [Web-Socket]
* CONCURRENT 1
  * [HTTPUV] creates __WEB_SOCKET__
* CONCURRENT 2
  * [R] pops message `ui=?` from [Web-Socket] (`runApp`)
  * [R] executes function `ui <- web_app_ui()` (`runApp`)
  * [R] pushes the result `ui` back onto [Web-Socket] (`runApp`)
* CONCURRENT 1
  * [HTTPUV] pops result `ui` from [Web-Socket] and sends back the HTML code of the web app `web_app_html = ui` to the browser
  * [Browser-B] renders `web_app_html` (which looks currently empty, because it only contains some javascript code)
  * [Browser-B] executes the javascript code from `web_app_html` , e.g. `shiny.js`, which causes the browser to establish a connection with __WEB_SOCKET__
* CONCURRENT 2
  * [R] establishes a connection with __WEB_SOCKET__ (`runApp`)
  * [R] inits objects `input`, `output` and `session` (`runApp`)
  * [R] executes function `server(input, output, session)` (`runApp`)
  * [R] creates session specific environment `ses` (`server`)
  * [R] reads objects `db` and `sctr` from `penv` and increments `penv$sctr` by one (`server`)
  * [R] initializes the following vars inside `ses`: `input`, `output`, `session`, `db`, `browser`, `const`, `rv`, `r`, `hndl` (`server`)

# Load Landing page

## Preconditions

* App is started (as described in usecase [[#Start the web app]]).
* A user connected to the web app, as described in usecase [[#Connect to Web App]].

## Required Steps

* CONCURRENT 1
  * [Browser-B] pushes value of cookie `login_jscookie` onto __WEB_SOCKET__, i.e. `input$login_jscookie <- <value>`
  * [R] checks dependencies of `hndl`, `r` and `output` and executes function `hndl_sc_login_cookie(ses)` because value `input$login_jscookie` has changed (`runApp`)
  * [R] checks if the session ID `sid = input$login_jscookie` exists in table `user_session_mapping` (`hndl_sc_login_cookie`)
  * ALTERNATIVE 1: `sid` exists
    * [R] executes `uid <- db$get_uid_of_sid(sid)` to get the user ID corresponding to `sid` from [Database](#database) (`hndl_sc_login_cookie`)
    * [R] executes `js$setcookie(session$token)` to update the session id stored in cookie `login_jscookie` of [Browser-B] (`hndl_sc_login_cookie`)
    * [R] executes `db$insert_cookie(uid, session$token)` to update session id stored in [Database](#database) (incl. expiry date) (`hndl_sc_login_cookie`)
    * [R] executes `ses$rv$user$id` to update the user ID in the current session environment (`hndl_sc_login_cookie`)
  * ALTERNATIVE 2: `sid` does not exist
    * [R] executes `js$rmcookie()` to remove the invalid browser cookie (`hndl_sc_login_cookie`)
  * [R] sets `rv$login_checked$cookie` to TRUE (`hndl_sc_login_cookie`)
* CONCURRENT 2
  * [R] executes all startup handlers, initialized during `init_hndl_su`, i.e. `hndl_oauth(ses)` (`runApp`)
  * [R] executes `hndl_oauth_github(ses)` to check if user comes back from github [OAuth2.0 Flow](#login-via-oauth20) (`hndl_oauth`)
  * [R] executes `hndl_oauth_auth_spang_lab(ses)` to check if user comes back from auth.spang-lab OAuth2.0 Flow (`hndl_oauth`)
  * [R] executes `rv$login_checked$auth_spang_lab <- TRUE` to mark that OAuth2.0 route as checked (`hndl_oauth`)
  * [R] executes `hndl_oauth_google(ses)` to check if user comes back from google OAuth2.0 Flow (`hndl_oauth`)
  * [R] executes `rv$login_checked$google <- TRUE` to mark that OAuth2.0 route as checked (`hndl_oauth`)
  * [R] executes `hndl_oauth_gitlab(ses)` to check if user comes back from gitlab OAuth2.0 Flow (`hndl_oauth`)
  * [R] executes `rv$login_checked$gitlab <- TRUE` to mark that OAuth2.0 route as checked (`hndl_oauth`)
  * [R] executes `hndl_oauth_gitlab_spang_lab(ses)` to check if user comes back from gitlab.spang-lab OAuth2.0 Flow (`hndl_oauth`)
  * [R] executes `rv$login_checked$gitlab_spang_lab <- TRUE` to mark that OAuth2.0 route as checked (`hndl_oauth`)
* [R] checks dependencies of `hndl`, `r` and `output` and executes function `hndl_sc_auth_completed(ses)` because all entries of `rv$login_checked` are TRUE (`runApp`)
* [R] fills `rv$user` with user information from [Database](#database) based on `ses$rv$user$id` (`hndl_sc_auth_completed`)
* [R] executes `insertUI` to display the actual Landing Page (`hndl_sc_auth_completed`)

**🛠️TODO**

# Login via UID and PW

## Preconditions

* App is started (as described in usecase [Start the web app](#start-the-web-app)).
* A user connected to the web app, as described in usecase [Connect to Web App](#connect-to-web-app)
* Landing Page has loaded

# Login via UID and PW

**🛠️TODO**

# Login via OAuth2.0

**🛠️TODO**

# Visualize Datasets

**🛠️TODO**

# Upload new Data

**🛠️TODO**

# Configure User Settings

**🛠️TODO**

# Configure App Settings

**🛠️TODO**

# Logout

**🛠️TODO**

<!-- Links -->
[User-U]: Roles#User
[New-User-N]: Roles#New-User
[Known-User-K]: Roles#Known-User
[Admin-User-A]: Roles#Admin-User
[Root-User-R]: Roles#Root-User
[Browser-B]: Roles#Browser
[Host-Machine]: Roles#Host-Machine
[Config-File]: Roles#Config-File
[R]: Roles#R
[HTTPUV]: Roles#HTTPUV
[Socket]: Roles#Socket
[Web-Socket]: Roles#Web
[Database]: Roles#Database
