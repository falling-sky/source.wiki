# Introduction

If you wish to run your own mirror of test-ipv6.com, that's great!   We
offer a couple of solutions to fetch the distribution files.

Generally speaking we _strongly_ recommend the **anonymous rsync over ssh** method.  Examples on these wiki pages will prefer rsync.

Tarballs are published for those that have a strong preference to them.

Developers planning on making changes (or forking the code) are welcome to clone and build from github. 


## About the Distributions


| Package | Notes | Links |
|---------|-------|-------|
| *mod_ip* | This is the Apache module needed for running the site.  | [[InstallModIP]]  |
| *content* | This is the content we serve end users - html, css, js.  | [[InstallContent]]  |
| *mtu1280d* | Emulates a Path MTU of 1280 for the PMTUD test. | [[InstallPMTUD]] |
| *extras* | Chart generation, possibly future utilities that don't need frequent updates.  | [[InstallCharts]]  |


## About the Branches 

| Branch | Notes |
|--------|-------|
| *stable*  | This is the branch that most people should track.  This will be updated with the main test-ipv6.com web site.  StayCurrent  |
| *test*  | Generally, you'll only use this when asked for testing a new feature.  |


# Using rsync

This is the highly preferred option for anyone not developing on this project.

Using rsync to download the full project into one place:

```Bash
mkdir $HOME/falling-sky
rsync -av fsky@rsync.test-ipv6.com:stable/. $HOME/falling-sky/.
```

Using rsync to download directory to the virtual host location
```Bash
# Content goes directly to the virtual host directory
mkdir /var/www/test-ipv6.example.com
rsync -av fsky@rsync.test-ipv6.com:stable/content/. /var/www/test-ipv6.example.com/.

# The other distibrutions 
mkdir $HOME/falling-sky
rsync -av fsky@rsync.test-ipv6.com:stable/mod_ip $HOME/falling-sky/.
rsync -av fsky@rsync.test-ipv6.com:stable/extras $HOME/falling-sky/.
```

Staying current is important.  Consider this in your crontab.  This syntax
represents a personal crontab; adjust if you're putting it into /etc/crontab .
```Bash
% crontab -e 
..
#  Update the mirror site every hour, at 30 minutes past the hour.
#  Please pick any number besides 30 - spread the load out on the master server.
30 * * * * rsync -aq --exclude site --delete fsky@rsync.test-ipv6.com:stable/content/. /var/www/test-ipv6.example.com/.
```


# files.test-ipv6.com Downloads 

Files will be posted to http://files.test-ipv6.com/ .   

The latest versions will be posted in http://files.test-ipv6.com/latest/ if
you wish to perform any kind of automation.

Alternately, you can easily find the most recent versioned and published files at:

* http://files.test-ipv6.com/content/stable/
* http://files.test-ipv6.com/mod_ip/stable/
* http://files.test-ipv6.com/mtu1280d/stable/
* http://files.test-ipv6.com/extras/stable/

# GitHub

Alternately, you can track the source via github.  This method will require
building the final files.  This assumes you have developer skills; not much
handholding.  This is actually a PITA; only bother if you plan on
contributing changes.  You can find the repository urls at https://github.com/falling-sky .



