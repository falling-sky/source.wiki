Thanks to the help of a *lot* of people and organizations, we have test-ipv6.com mirrors around the globe.  This is awesome for reliability in the eyes of customers and citizens; but brings new challenges as the Internet continues to evolve.

Part of the evolution in progress now is the move to TLS (or HTTPS) for everything.  We have organizations such as LetsEncrypt.org making SSL certificates free and easy to deploy.  And we're starting to see browsers warn more aggressively about non-HTTPS connections (example: https://www.chromium.org/Home/chromium-security/marking-http-as-non-secure).

I've actually had repeated queries about supporting HTTPS, especially in the last couple of years. And I've finally figured out how to do it, with the distributed mirrors.  All sites now answering as "test-ipv6.com" are HTTPS enabled (thank you, mirror operators, for your cooperation!).

## Adding HTTPS to your mirror 

The falling-sky code now understands HTTPS.  If you add HTTPS certificates to your mirror, it should work.  
  - Please make sure you get all of your names:
    - test-ipv6.example.com
    - ipv4.test-ipv6.example.com
    - ipv6.test-ipv6.example.com
    - ds.test-ipv6.example.com
    - mtu1280.test-ipv6.example.com
    - ds.v6ns.test-ipv6.example.com
  - Please **do not force** HTTPs.  See https://test-ipv6.com/faq_https for more information.
  - Your users, when visiting with HTTP, will be told about HTTPS (if it works), along with the same link above explaining the differences.

Please tell me, jfesler@test-ipv6.com, about it - so I can update you I the mirrors list.  Until then, your mirror will be missing on the mirrors list for https users (As of this writing, about half the mirrors are now HTTPS enabled).


## Making the LetsEncrypt process work for test-ipv6.com

This explains how I'm handling the LetsEncrypt challenge, for mirrors answering *as* "test-ipv6.com".

  - Mirrors will redirect the LetsEncrypt ACME challenge path, back to my server.
  - I will generate requests for my domains; as well as for test-ipv6.example.com.
  - I will periodically update certificates, and push the certificates+keys to each appropriate server
  - I will configure Apache HTTPD for each certificate; and restart Apache.

To do the above, I realistically need to "own" the VM in question.  This means I have had to give up a few mirrors, due to not being able to get ssh/sudo access and permission to make changes.

## HTTP/2 and other future work
Or, **Moving away from Apache2**

To Apache HTTPD's credit, it has been the standard web server of choice for 20+ years.  However, it was designed at a time when preforking daemons was the state of the art for serving. 

I have a goal of replacing the https server, with one built under the Go language.

 - HTTP1, HTTP2 support, with HTTPS 
 - Potentially: QUIC (if/when it makes sense)
 - ISP and ASN lookup (replacing "http://lookup.test-ipv6.com/ip/")
 - DNS support (serving and AXFR; auto-populating the important bits)
 - MTU1280 support (including making sure ip6tables has the required rule)

Ideally, I want to have a binary with a single config file, that knows how to serve HTTP, HTTPS, DNS, /site/config.js, etc.

One of the important bits for me is to move "http://lookup.test-ipv6.com" back to "http://test-ipv6.com".  Right now, it is an external standalone service, with failover between two sites (US and NL).  I'd like to get all of the "test-ipv6.com" transparent mirrors able to run this lookup service, for performance.

The main downsides to building a binary: At this time, I can not open source it; nor publish it, relating to terms of an employment contract.  This means I can only push this binary to hosts I control.  It is possible that there is a future where my binary can be distributed; and if that happens, it will simplify deployment significantly (handling dns, iptables, and http all at once).  It will also simplify the DNS hacks we have.

## What about Nginx?  It does HTTP/2

It does!  But I don't know it well; and it won't meet my other goals.

However, it may still be useful for many of the mirror sites.  If anyone wants to contribute documentation on using Nginx instead of Apache, I'll gladly add them as a contributor so they can edit this wiki.  If there's anything I can publish with the web site (similar to the .htaccess file I publish), let me know.  Ideally, someone who really knows Nginx well will do the initial work here, as the site does have some complexities.

 - forcing headers on /images/
 - forcing different headers on /images-nc/
 - a replacement for /ip/    (can this be done in Lua? php?)
 - a replacement for /survey.php (or, make php available)
 - a replacement for /comment.php  (or, make php available)
 - content negotiation based on Accept-Language  and Accept-Encoding (we ship both uncompressed and gzipped content for a variety of languages).

## Future of Apache2 

While I have a personal desire to do something different, support for Apache2 is not going away.  I just believe the current packaging is cumbersome, heavy, and unable to combine the elements I want combined. 

That said, what we have now, works (other than deferring ISP/ASN info lookups to http://lookups.test-ipv6.com/ip/).  I won't remove the wiki pages or the generated Apache2 configs, as long as they are reasonable to maintain.  For the most part, they haven't needed too much change, other than the Apache22 to Apache24 jump.


-Jason 
Dec 9, 2017; updated Dec 28, 2017