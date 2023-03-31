# OAuth2.0

OAuth 2.0 is an open standard protocol for __authorization__ that enables third-party applications to access user data from various sources such as Google, Facebook, and Twitter without the need to access the user's login credentials. It provides a secure and standardized way for users to grant permissions to applications and services without revealing their login credentials. OAuth 2.0 involves the exchange of tokens between the resource owner (the user), the client (the third-party application), and the authorization server (the service provider). The client uses the access token provided by the authorization server to access protected resources on behalf of the user. OAuth 2.0 is widely used for mobile and web applications, social media, and cloud services, allowing users to share their data with third-party applications while maintaining control over their data privacy.

# OpenID Connect

OpenID Connect is an __authentication__ protocol built on top of [OAuth 2.0]. It is designed to provide an easy and secure way for users to authenticate themselves across different web applications and services. OpenID Connect works by allowing users to authenticate themselves with an identity provider (IdP) that they trust, such as Google, Facebook, or Microsoft.

When a user wants to log in to an application that supports OpenID Connect, they are redirected to their IdP's login page. The user enters their credentials on the IdP's login page, and the IdP then issues an ID token to the user's browser. The ID token contains information about the user, such as their name, email address, and other relevant attributes.

The user's browser then sends the ID token to the application, which verifies the token's signature to ensure that it was issued by a trusted IdP. The application can then use the information in the ID token to identify the user and grant them access to the application.

OpenID Connect provides several benefits, including improved security and user experience. By allowing users to authenticate themselves with a trusted IdP, OpenID Connect reduces the risk of phishing and other types of attacks. It also eliminates the need for users to create and remember multiple usernames and passwords for different applications, making it easier for them to access the services they need.

# Shinyserver

Shinyserver is a program for automatic hosting of [Shiny](https://shiny.rstudio.com/) apps. It is developed at [github.com/rstudio/shiny-server](https://github.com/rstudio/shiny-server) and the documentation can be accessed at [docs.posit.co/shiny-server/](https://docs.posit.co/shiny-server/).

## Installation

See [posit.co/download/shiny-server/](https://posit.co/download/shiny-server/)

## Config File

`/etc/shiny-server/shiny-server.conf`

```ini
# Define the user we should use when spawning R Shiny processes
run_as shiny;
# Keep all logs, even when session are closed successfully
preserve_logs true;
# Define a top-level server which will listen on a port
server {
    # Instruct this server to listen on port 3838
    listen 3838;
    # Define the location available at the base URL
    location / {
        # Run this location in 'site_dir' mode, which hosts the entire directory
        # tree at '/srv/shiny-server'
        site_dir /srv/shiny-server;
        # Define where we should put the log files for this location
        log_dir /var/log/shiny-server;
        # Should we list the contents of a (non-Shiny-App) directory when the user
        # visits the corresponding URL?
        directory_index on;
    }
}
```

## Log File

* `/var/log/shiny-server.log`: contains information related to [Shinyserver] itself, rather than a particular Shiny application
* `/var/log/shiny-server/`: contains information for each R Shiny process for location blocks configured as `app_dir` or `site_dir` (see [Config File](#config-file))
* `~/ShinyApps/log/`: contains information for each R Shiny process for locations configured as `user_dirs` or `user_apps`

Source: <https://docs.posit.co/shiny-server/#logging-and-analytics>

## Control commands

```bash
# Start/stop/restart
systemctl start shiny-server
systemctl stop shiny-server
systemctl restart shiny-server
# Reload config file while keeping server and Shiny processes running without interruption
systemctl kill -s HUP --kill-who=main shiny-server
# Status
systemctl status shiny-server
# Enable/Disable autostart at boot time
systemctl enable shiny-server
systemctl disable shiny-server
```

Source: <https://docs.posit.co/shiny-server/#stopping-and-starting>

## Host apps from HOME

Add a location configured as `user_dirs` to the server block in the [Config File](#config-file)

```ini
preserve_logs true; # keep all logs, even when session are closed successfully
server {
    listen 3838;
    location /apps { # use `/apps` instead of `/` for "normal" apps
        run_as shiny; # move `run_as` directive into location block
        site_dir /srv/shiny-server;
        log_dir /var/log/shiny-server;
        directory_index on;
    }
    location /users { # add new location block
        run_as :HOME_USER:; # run each "user app" as the user who owns the corresponding home folder
        user_dirs; # use each `/home/<user>/ShinyApps/` folder as site dir
    }
}
```
Source: <https://docs.posit.co/shiny-server/#home_user>

Now you should be able to access any app hosted from `/home/<user>/ShinyApps/<app>` via `localhost:3838/users/<user>/<app>`. E.g. if your username is tobi and you copy the example app shipped with shinyserver to your home directory using command `cp -r /srv/shiny-server/sample-apps/hello ~/ShinyApps/`, you can access it via `localhost:3838/users/tobi/hello`.

**Important**: you can only access the shinyserver website via `localhost:3838/apps/` **not** via `localhost:3838/apps`, i.e. the trailing slash is required. To make shinyserver accessible via a nice domain name and without trailing slash, see [Nginx].

# Nginx

NGINX (pronounced "engine x") is a web server that can also be used as a reverse proxy, load balancer, mail proxy and HTTP cache (source: [Wikipedia](https://en.wikipedia.org/wiki/Nginx)). There are two versions os NGINX, a paid version called *NGINX Plus* and an open source version called *NGINX Open Source*. Whenever we talk about NGINX in the following, we mean the Open Source version. NGINX is developed at [hg.nginx.org/nginx](http://hg.nginx.org/nginx/) and the documentation can be accessed at [docs.nginx.com](https://docs.nginx.com/).

## How to find the config file

Use command `sudo nginx -t` to test the configuration file and print it's path. On Ubuntu 22.4 it's located at `/etc/nginx/nginx.conf`. The default config should look approximately like this:

```ini
user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;
events {
	worker_connections 768;
}
http {
	sendfile on;
	tcp_nopush on;
	types_hash_max_size 2048;
	include /etc/nginx/mime.types;
	default_type application/octet-stream;
	ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3; # Dropping SSLv3, ref: POODLE
	ssl_prefer_server_ciphers on;
	access_log /var/log/nginx/access.log;
	error_log /var/log/nginx/error.log;
	gzip on;
	include /etc/nginx/conf.d/*.conf;
	include /etc/nginx/sites-enabled/*;
}
```

## How to configure a reverse proxy

Add a new `server` directive to a file that is sourced by the nginx [config file](#how-to-find-the-config-file) e.g. `etc/nginx/sites-enabled/imlui.tux1404.tk` containing the required instructions. An example is shown below. All lines related to SSL in the example below require to obtain valid certificates first, as described in section [Enable SSL Encryption](#enable-ssl-encryption). After making the required changes, use command `nginx -t` to test the configuration and command `systemctl reload nginx` to reload nginx.

```conf
server {
	server_name imlui.tux1404.tk www.imlui.tux1404.tk;
	listen 443 ssl; # managed by Certbot
	ssl_certificate /etc/letsencrypt/live/www.tux1404.tk/fullchain.pem; # managed by Certbot
	ssl_certificate_key /etc/letsencrypt/live/www.tux1404.tk/privkey.pem; # managed by Certbot
	include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
	ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
	location / {
		proxy_pass http://localhost:3838/users/imlui/imlui/;
		include proxy_params;
		# Copied from https://support.posit.co/hc/en-us/articles/213733868-Running-Shiny-Server-with-a-Proxy
		proxy_redirect / $scheme://$http_host/;
		proxy_http_version 1.1;
		proxy_set_header Upgrade $http_upgrade;
		proxy_set_header Connection $connection_upgrade;
		proxy_read_timeout 20d;
		proxy_buffering off;
	}
}
```

**Important:** the above example uses the `$connection_upgrade` variable. If this variable doesn't exist yet in your configuration, you should add it to the `html` block in your [config file](#how-to-find-the-config-file), e.g.

```ini
user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;
events {
	worker_connections 768;
}
http {
	sendfile on;
	tcp_nopush on;
	tcp_nodelay on;
	keepalive_timeout 65;
	types_hash_max_size 2048;
	include /etc/nginx/mime.types;
	default_type application/octet-stream;
	ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3; # Dropping SSLv3, ref: POODLE
	ssl_prefer_server_ciphers on;
	access_log /var/log/nginx/access.log;
	error_log /var/log/nginx/error.log;
	gzip on;
	include /etc/nginx/conf.d/*.conf;
	include /etc/nginx/sites-enabled/*;
	# Added Manually
	map $http_upgrade $connection_upgrade {
		default upgrade;
		'' close;
	}
}
```

## How to enable SSL Encryption

To enable SSL Encryption for any domain, just follow the instructions at [letsencrypt.org/getting-started](https://letsencrypt.org/getting-started/).

__Note:__ in order to enable SSL Encryption you first need a domain pointing to the machine on which NGINX is running. For information on how to register new domains, follow the instruction from any [Domain Name Registrar](https://de.wikipedia.org/wiki/Domain_Name_Registrar). A relatively unreliable but cost-free domain name registrar that is suitable for testing is [freenom.com](https://freenom.com).

__Example:__ the commands used to setup SSL Encryption on a machine running Ubuntu22.04 were:

```bash
# Remove certbot-auto and any Certbot OS packages
sudo apt-get remove certbot
# Ensure that your version of snapd is up to date
sudo snap install core
sudo snap refresh core
# Install Certbot
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
# Get and install your certificates
sudo certbot --nginx -d imlui.tux1404.tk -d www.imlui.tux1404.tk
# Test automatic renewal
sudo certbot renew --dry-run
# Visit https://yourwebsite.com/ to confirm that Certbot worked
```

This will create the following files in `/etc/letsencrypt/live/`:

```bash
README
www.tux1404.tk/
    cert.pem
    chain.pem
    fullchain.pem
    privkey.pem
    README
```

Those files can then be used to [configure a reverse proxy](#how-to-configure-a-reverse-proxy) pointing to a shiny app.
