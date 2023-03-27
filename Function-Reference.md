**⚠️Technical section**: this file is only relevant for IMLUI developers and people that want to understand the internal details of IMLUI.

**🛠️TODO**: generate this whole file completely automatically from code.

## app

## browser

## cli

## config

## db

## dyn

## hndl

In *shiny* there are two ways to implement reactivity: *observers* and *reactive expressions*. In contrast to to reactive expressions, observer do not return any values and therefore do not cache their return values. Also, observers are immediately executed, as soon as their dependencies change. Reactives are executed only when their return value is used. There is no clear-cut decision boundary of when to prefer one method over the other, but as a rule of thumb I'm going to do it as follows: everything that writes to `output` should be a reactive expression. Everything that stores a state in [[State#ses$rv]] should be an observer. Everything in between can be either one, although *button-press-actions* and *one-time-startup-actions* should (almost certainly) be implemented as observers.

### hndl__sys

Functions to be run on system events, such as `session_end` or `bookmarked`:

* `hndl__sys__exit` (previously `act_store_appstate`)
* `hndl__sys__bookmarked` (currently not existing, as `shiny::updateQueryString` is called directly)

### hndl__oauth

Functions for handling returns from oauth 2.0 providers (should be run during startup, initialized in `init_hndl_su`):

* `hndl__oauth__github` (previously `act_set_auth_state_if_returning_from_github_login`)
* `hndl__oauth__auth_spang_lab`
* `hndl__oauth__google`
* `hndl__oauth__gitlab`
* `hndl__oauth__gitlab_spang_lab`

### hndl__btn

Functions for handling button presses (initialized in `init_hndl_btn`):

* `hndl__btn__login` (previously `act_set_auth_state_based_on_credentials`)
* `hndl__btn__login_github` (previously `act_start_github_oauth2_flow`)
* `hndl__btn__login_auth_spang_lab`
* `hndl__btn__login_google`
* `hndl__btn__login_gitlab`
* `hndl__btn__login_gitlab_spang_lab`
* `hndl__btn__logout` (previously `act_act_remove_cookie_and_reload_session`)

### hndl__sc

Functions for handling state changes (initialized in `init_hndl_sc`):

* `hndl__sc__user_id` (previously `act_restore_appstate`)
* `hndl__sc__client_data` (previously `hndl_sc_client_data`)
* `hndl__sc__login_jscookie`
* `hndl__sc__auth_completed`: should be called as soon as all elements of `ses$rv$login_checked` are TRUE. Sets `ses$rv$user$id <- "public"` if it is still `NULL`. Note: I guess `rv$user$id` and `rv$login_checks$*` could also be implemented as reactives, which get executed as soon as `user$id` is requested. Not sure which version is more efficient. Maybe they are in fact equal. Also, this function might be better named 

## html

### html__navbar

## init

### init__hndl

### init__rs

## plot

## render

## s3

## ui

## ui__navbar

### ui__navbar__item

### ui__navbar__menu

### ui__tab

### ui__tab__models

### ui__tab__settings

### ui__tab__user

### ui__tab_datasets

## util
