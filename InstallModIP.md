#summary mod_ip - Apache module for falling-sky.

# mod_ip setup 

Most of the logic for falling-sky is in the client-side JavaScript code. The
web server clear has a role to play in delivering that code to the end user.

A critical part of the falling-sky code is on the server side instead of the
client.  The client requests a simple task from the server - to report the
IP address of the client, in a JSONP compatible response.

This web service call is done several times for each end user; so
performance of this is important.  This is implemented as an Apache module,
written in C.  This module tripples the performance as compared to running a
PHP equivalent.  Since test-ipv6.com is not commercially funded (either via
advertising or via sponsors), this performance gain is important.

This module also, on request, will identify the ISP involved for a given
request.  This is used by the site to show the user which network they are
connected to; as well as to help with detecting IPv6 tunnel providers.

# Downloading mod_ip 


 * http://files.test-ipv6.com/mod_ip/stable/
 * `rsync fsky@rsync.test-ipv6.com/stable/mod_ip/`

See (DownloadOptions)[DownloadOptions.md] for a full list of options.


# Building mod_ip 


```
    # after downloading a mod_ip-xxx.tgz from one of the web sites above
    tar xfz fsky-mod_ip-version.tgz
    cd fsky-mod_ip-version
    ./configure
    make
    make install
```

or 

```
   # rsync
   rsync -av "fsky@rsync.test-ipv6.com:stable/mod_ip" . --delete
   cd ./mod_ip
   ./configure   
   make
   make install  
```


After this is done, you'll want to update your Apache configuration to load mod_ip.so.  This is in my /usr/local/etc/apache22/httpd.conf (as an example).

```
% grep mod_ip /usr/local/etc/apache22/httpd.conf
LoadModule mod_ip_module      libexec/apache22/mod_ip.so
```


If you are setting up a mirror of test-ipv6.com, the example web server configs will take care of setting up `/ip/` for you. 

If you're using `mod_ip` for your own projects, you'll need to configure it for your web site:


```ApacheConf

    <VirtualHost test-ipv6.com>
 ..

    # mod_ip - reports IP address.  CGI arguements: callback= and fill=
    # This is a custom module in the test-ipv6.com archive.
    # This was implemented as a module for performance reasons.
    # /ip/ is *the* single most requested element (9 or more times per client!)
 
   <LocationMatch ^/ip/?$>
     SetHandler mod_ip
    </locationMatch>

..

    </VirtualHost>

```

# Restart apache! 

Depending on your OS, one of these might work:
 * `sudo /usr/local/sbin/apachectl restart`    or
 * `sudo svn httpd restart`

If neither of those work, consult your operating system's manual; or even better, do a web search.