
# Installation Prerequisites

## Clue 

_First, a warning._

This project is not neccesarilly the easiest to get going. This is not
something you'll be able to simple `./configure ; make ; make install` and
expect to be done.  You'll instead find several things will need to be
touched, in order to make this work.  Such is the nature of this beast. 
Perhaps over time we will get closer; to reach that goal I'll need people to
contribute towards the project.  Until then, expect more than a few rough
edges.

*You can help* by improving this documentation!  Ask jfesler for r/w access.

## Root level access 

Ideally, you'll run this in a dedicated VM or VPS. That said, the main site
http://test-ipv6.com is in a shared hosting situation right now.  The key
bit is that you've got root access; and permission to install custom Apache
modules and configurations.

## IPv6 

It may seem obvious.. but.. the falling-sky code requires your server to
have IPv6.  Multiple web server tests are ran against your IPv6 address.  It
may be possible to fake this with a translating load balancer - but will
require code modifications.  Currently, we assume that the connection to us
is from the browser, not from a translation device.

Additionally: It is *highly* desirable that you have native IPv6; not
tunneled via Hurricane Electric's TunnelBroker, or Sixxs, or any of the
other free tunnel services.  Particularly for anyone wishing to run
a public mirror.

## DNS 

You will need a domain name, or a subdomain off of your existing domain
name.  ie: "example.com" or "test-ipv6.example.com".

You will need to be able to create DNS entries off of the chosen domain or
subdomain name.  Meaning, you need to control DNS for that domain/subdomain.

You will need to be able to create new DNS authoritative servers,
specifically for the project, for one of the tests.  If you use the same
host, you need to set up this second instance of your DNS server in such a
way that it gets unique configuration, unique IP address, and unique zone
data, from your main DNS instance.

You need to either be able to run [ISC Bind](http://www.isc.org/software/bind),
or follow the examples from it, on the DNS server of your own choice.


## Apache and PHP

Please ensure the following are installed.

Apache `httpd`. Any version is OK; but for best results, version 2.2.x is recommended. Modules: `mod_headers`, `mod_expires`, `mod_env`, `mod_usertrack`, `mod_rewrite`.

PHP 5.2 or higher

mod_ip (part of this project, separate download).  This is a C based module that handles most requests from clients; it gives the client their IP address (along with any extra intelligence we can gather).

# Firewall Access

You'll need to have the ability to open up port 80 (TCP) for web traffic, on both IPv4 and IPv6.

You'll need to have the ability to open up port 53 (UDP) for DNS serving, with a custom instance of "bind" (or comparable DNS server).

You'll want to make sure your ICMPv6 filtering is proper; that you don't break PMTUD.  Hint: Don't block all ICMPv6.



# Optional 


## Charts 

On [InstallCharts](InstallCharts.md) you'll see additional requirements, if you want to graph the results from people visiting your site.

## Developers 

If *building* new features as a developer, you'll need the
[Template](http://cpan.uwinnipeg.ca/module/Template) module.  This is used
to combine source files to produce the distributable HTML, JavaScript, and
CSS.

You'll also need html tidy, and yuicompressor.

You'll also need an excess of hair to pull out.


Christian Schmidt reports that on his system (Debian Squeeze) he had to install and configure the locale. This may affect other distributions as well.
{{{
> It is UTF 8, but at some point the installation process wrecked the
> special characters (made ??? in the .js-files). I just had default
> locales installed. After a short apt-get install locales, and selection
> of an UTF8 locale (mine: de_DE-UTF8) everthing worked like a charm.
}}}