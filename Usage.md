# Getting started

The easiest way to start imlui is by entering the following command in a R session:

```R
imlui::serve_web_app()
```

Congratulations! Now imlui is served on port 8080 of your local PC. That means, you can access it via URL <http://localhost:8080>. However, right now, the website can only be accessed from you local machine and as soon as you close the R session, the site won't be served any more. Read on for information on how to improve those things.

# Autostart IMLUI on System Startup

## Autostart on Linux and MacOS

### Host via Shinysever

1. Install [Shinyserver](Technologies#shinyserver)
2. Configure Shinyserver, so that every user can [host apps from HOME](Technologies#host-apps-from-home)
3. Create a new user `imlui`
4. Login as `imlui`
5. Create a new folder `~/ShinyApp/imlui/`
6. Create `~/ShinyApp/imlui/app.R` with following content:
   ```R
   imlui::serve_web_app(via_shinyserver = TRUE)
   ```

Now you should be able to access IMLUI via <http://localhost:3838/users/imlui/imlui/>.

## Autostart on Windows

🛠️TODO

# Go online

To make imlui accessible from outside your private network, you need make sure that:

1. Your router forwards connections to the computer imlui is running on
2. Configure your firewall so it allows connection to the port imlui is served on
3. Make sure your PC can be accessed via a static IP
4. [Optional]: Regist
5. [Optional]:

All of the above steps are not imlui specific tasks, but are required for hosting any web service. To find instructions for each of those tasks, just google them and read/view some of the resulting tutorials/blogs/videos.