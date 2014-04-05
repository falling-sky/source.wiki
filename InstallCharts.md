
Setting up the charts is probably the least automated part of setting up the mirror.  Thankfully, these get touched the least; it will be rare that I ask you to update the chart scripts; or warn that your charting might break.

# Prerequisites 

 * `librrdtool` with developer headers
 * `perl` . I've tested 5.10 myself;  nothing is fancy here though.
 * perl modules: `JSON`, `RRDs`
 * patience, and perhaps a willingness to improve these docs for others


# Downloading the extras package 

 * http://code.google.com/p/falling-sky/downloads/list
 * http://files.test-ipv6.com/extras/stable/
 * rsync -a fsky@rsync.test-ipv6.com:stable/extras/. falling-sky-extras

See DownloadOptions for a full list of options.


## From source .. 

 * Check out the source tree.  
 * You may optionally just check out the extras directory of the tree.


# Files 

After extracting the files from the archive, you'll see (at least) these:

 * `falling-sky-chart.pl` is the charting script
 * `falling-sky-chart.a29.pl` is the PII removal script (needed just once, see bottom of page)
 * `falling-sky-chart.sql` is the SQL setup for the database 

# Database setup 


## First Time Setup 

Do this only if you have not set up the database yet.

Database setup is required for both storing end user results, as well as generating graphs. 

These instructions assume you're at least a bit familiar with mysql. If not, seek competent help.  Or consider skipping this feature of the mirror site entirely.

 # Install and start mysql per your OS instructions.
 # Create a mysql database; call it `testipv6`.  
 # Create a unique username and password in mysql
 # Grant access to the `testipv6` database to this username and password.
 # `mysql -u USERNAME -p testipv6 < falling-sky-chart.sql `
   * This is the same `create.sql` as found in the charts directory.
   * You will be asked for the password.  
   * This command *will drop* any *previous tables* you had in this database; only run this once.

## Upgrading 

No special instructions at this time for the database.

# private.js setup 

In your site's `private.js` you'll need to configure the database host, database name, username, and password.  This should be in your site's `/site/private.js` file.  On my server, this is in `/usr/local/www/data/virt/beta.test-ipv6.com/site/private.js` (as an example).

You'll also want to edit the "paths" section, to reflect where you would like the rrd files stored, and where images should go.  Images should be in `/site/chart/`.  On my server, this is in `/usr/local/www/data/virt/beta.test-ipv6.com/site/charts/`.

Please spend a few moments thinking about where you want the data to be.  If you want the data in your web site directory, bury it under the /site/ path (so it won't be accidentally wiped on an upgrade). Also, if it is in your web directory, your .rrd files will be readable.  I don't see a big issue with this, but it is worth pointing out.  You can have the rrd files go anywhere you want, so long as the directory permissions will work. 

```JavaScript
PrivateConfig =
{
...
  "db": {
    "host": "localhost",
    "db": "testipv6",
    "username": "sampleusername",
    "password": "samplepassword",
  },
  "paths": {
    "rrd": "/path/to/test-ipv6.example.com/site/rrd",
    "png": "/path/to/test-ipv6.example.com/site/charts",
  },
...
}
```


# config.js setup 

Your `config.js` will also need updating.  Make sure that in the `options` section, that "survey" is enabled and configured like this:

```JavaScript
MirrorConfig =
{
...
   "options": {
    "show_stats": "/stats.html",
    "survey": "/survey.php",
    "comment": "/comment.php",
    "ip": "/ip/",
  },
...

```


# Testing survey posting 

Visit your site.  Make sure the survey runs.  You'll know by the message *"(Updated server side IPv6 readiness stats)"*.  If you have errors, fix them, before worrying too much about charts.

## Testing image generation 

```
 ./falling-sky-chart.pl --config /path/to/site/config.js
```

Adjust that to suit your particular needs.



### Enabling in cron 

If you like what you see (warning: You may not have much data yet..),  then you can set up a cron job.  You can also relocate the `falling-sky-chart.pl` script to the location of your choice.

Use `crontab -e` if you're using per-user crontabs; or edit /etc/crontab .   The recommended frequency for updating graphs is hourly.

```
# Example of a per-user crontab
MAILTO: email@example.com
0 * * * * /path/to/falling-sky-chart.pl --config /path/to/config.js
```

If you're using `/etc/crontab` it might need to look more like this:

```
# Example for /etc/crontab entry
MAILTO: email@example.com
0 * * * * username /path/to/falling-sky-chart.pl --config /path/to/config.js
```

# Removing IP and Cookies 

*Existing mirrors only*

Due to the number of mirrors operating in the European Union; and the number of those mirrors that may not have disabled statistics, we are adjusting how we do stats.  We feel they are slightly less accurate (same user, multiple tests = multiple hits in the graph).  However, trying to managing A29 requirements globally with reference to the physical location of a server, is .. not worth it.

For existing mirrors, you can (once you are current with falling-sky-content), can go in to your database and alter it, removing all potential PII.

```
 mysql -h databasehost -u databaseuser -p  databasename
 [password]
 mysql> update survey set ip4="a29" where ip4 != '';

 mysql> update survey set ip6="a29" where ip4 != '';
 mysql> update survey set ip4="a29" where ip4 != ''; 
 mysql> update survey set survey.cookie = rand() where survey.cookie != '';
```

*Easier alternate*

If you upgrade your "extras" directory, you can run
```
  falling-sky-chart.a29.pl --config /path/to/site/config.js
```

... which will do the same SQL statements documented above.

