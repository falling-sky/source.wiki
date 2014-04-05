# Introduction

If you wish to run your own mirror of test-ipv6.com, that's great!   We
offer a couple of solutions to fetch the distribution files.

Generally speaking we _strongly_ recommend the **anonymous rsync over ssh** method.  

Tarballs are published for those that have a strong preference to them.

Cloning the git tree from GitHub is also an option; but one that is recommend only to people wishing to make code changes.  The build process is cumbersome and adds several requirements.  While we don't mind people forking the code; and actually do encourage people to submit code changes; the reality is that most mirror operators won't.  If you're just wanting to operate a mirror, please strongly consider the rsync system.

## About the Distributions


| Package | Notes | Links |
|---------|-------|-------|
| *mod_ip* | This is the Apache module needed for running the site.  | [InstallModIP](InstallModIP.md)  |
| *content* | This is the content we serve end users - html, css, js.  | [InstallContent](InstallContent.md)  |
| *extras* | Chart generation, possibly future utilities that don't need frequent updates.  | [InstallCharts](InstallCharts.md)  |

## About the Branches 

| Branch | Notes |
|--------|-------|
| *stable*  | This is the branch that most people should track.  This will be updated with the main test-ipv6.com web site.  StayCurrent  |
| *test*  | Generally, you'll only use this when asked for testing a new feature.  |


# Download Methods

## Quick Links for Stable

| Method | Content | Apache Module | Extras |
|--------|---------|---------------|--------|
| [files.test-ipv6.com](http://files.test-ipv6.com) | [content](http://files.test-ipv6.com/content/stable/) | [mod_ip](http://files.test-ipv6.com/mod_ip/stable/) | [extras](http://files.test-ipv6.com/extras/stable/) |
| rsync over ssh  | `fsky@rsync.test-ipv6.com:stable/content/.` | `fsky@rsync.test-ipv6.com:stable/mod_ip/.` |  `fsky@rsync.test-ipv6.com:stable/extras/.` |



## files.test-ipv6.com Downloads 

Files will be posted to http://files.test-ipv6.com/ .   

The latest versions will be posted in http://files.test-ipv6.com/latest/ if
you wish to perform any kind of automation.


## rsync.test-ipv6.com using anonymous ssh rsync 

We are using rsync wrapped with ssh to publish the files and content.  The
use of ssh is specifically such that you can fingerprint the publishing
system; and be warned if the fingerprint changes later (perhaps due to
malicious DNS poisining).  The ssh login has no password; no key; and is
restricted to serving only our rsync files as read-only.


To get the entire "stable" or "test" checkouts, use one of these:

```
rsync -e ssh "fsky@rsync.test-ipv6.com:stable/."  /path/to/stable/.
rsync -e ssh "fsky@rsync.test-ipv6.com:test/."  /path/to/test/.
```

To stay current, you can do something like this; note you should run this by hand at least once, to populate your `.ssh/known_hosts`.

```
rsync -e ssh fsky@rsync.test-ipv6.com:stable/content/.  /var/www/html/. --exclude site -av --delete
```



## github

Alternately, you can track the source via github.  This method will require
building the final files.  This assumes you have developer skills; not much
handholding.  This is actually a PITA; only bother if you plan on
contributing changes.  You can find the repository urls at https://github.com/falling-sky .



