
# Content setup 

Most of the logic for falling-sky is in the client-side JavaScript code. This code is pretty much the same for all mirror sites.  Any dynamic configuration is maintained by you, in a separate config file (`/site/config.js` and `/site/private.js`).

Because the mirror content is (now) designed to be mirrored and identical across sites, the content is now in its own package.


# Downloading content 


 * http://code.google.com/p/falling-sky/downloads/list
 * http://files.test-ipv6.com/content/stable/
 * rsync -a fsky@rsync.test-ipv6.com:stable/content/. falling-sky-content

See DownloadOptions for a full list of options.


# Installing content 


```
    # after downloading a fsky-content-xxx.tgz from one of the web sites above
    tar xfz fsky-content-version.tgz
    rsync fsky-content-version/. /path/to/test-ipv6.example.com/. -av --delete --exclude site

    # Prep new directories for site configs, charts
    mkdir -p /path/to/test-ipv6.example.com/site/charts

```

or 

```
   # rsync
   rsync -av "fsky@rsync.test-ipv6.com:stable/content/." "/path/to/test-ipv6.example.com/."  --delete --exclude site
```


# Staying in sync 

If you use rsync, and you want to automate keeping it current, you can do this in a cron job:

```
% crontab -e 
 ..

#  Update the mirror site every hour, at 30 minutes past the hour.
#  Please pick any number besides 30 - spread the load out on the master server.
30 * * * * rsync fsky@rsync.test-ipv6.com:stable/content/. /var/www/html/. --exclude site -a -q --delete

```