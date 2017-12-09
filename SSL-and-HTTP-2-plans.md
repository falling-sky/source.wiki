Thanks to the help of a *lot* of people and organizations, we have test-ipv6.com mirrors around the globe.  This is awesome for reliability in the eyes of customers and citizens; but brings new challenges as the Internet continues to evolve.

Part of the evolution in progress now is the move to TLS (or HTTPS) for everything.  We have organizations such as LetsEncrypt.org making SSL certificates free and easy to deploy.  And we're starting to see browsers warn more aggressively about non-HTTPS connections (example: https://www.chromium.org/Home/chromium-security/marking-http-as-non-secure).

I've actually had repeated queries about supporting HTTPS, especially in the last couple of years.  I've spent a fair bit of time trying to figure out the logistics, around things that are particular to how test-ipv6.com mirrors are distributed around the world, and actually operated by organizations other than myself.

An average web site, hosted in a single place, or at least on an ISP with shared storage, can easily automate LetsEncrypt's process, and set up free certificates.    Regardless of which single node responds to the LetsEncrypt proof of identity challenge, all the nodes are able to retrieve the randomly generated challenge code.

By comparison, test-ipv6.com is distributed - any node in the world might get the LetsEncrypt request; not the server that actually generated the certificate request.   This makes it hard for any volunteer to get certificates for both their own domain (test-ipv6.example.com) plus mine (test-ipv6.com) - which is required for a working certificate.

**Making the LetsEncrypt process work for test-ipv6.com:**

The plan I have is thus:

  - Mirrors pretending to be "test-ipv6.com" will be restricted to those I can administer.
  - Mirrors will redirect the LetsEncrypt ACME challenge path, back to my server.
  - I will generate requests for my domains; as well as for test-ipv6.example.com.
  - I will periodically update certificates, and push the certificates+keys to each appropriate server
  - I will configure Apache HTTPD for each certificate; and restart Apache.

To do the above, I realistically need to "own" the VM in question.  This means potentially giving up mirrors in a few strategic places.

**Making the LetsEncrypt process work for test-ipv6.example.com:**

For those of you running mirrors under your own domain, such as test-ipv6.example.com.. please do not deploy HTTPS for your mirrors until after I send a general announcement.  The javascript client right now will not work correctly with it, and needs to be fixed.  

**HTTP/2 support on test-ipv6.com**

To Apache HTTPD's credit, it has been the standard web server of choice for 20+ years.  However, it was designed at a time when forking daemons was the state of the art for serving.

I am to build a golang-based server, which supports HTTP/1 and HTTP/2 out of the box.  HTTP/2 requires TLS, hence this being related work.  It may even be possible to put in QUIC support, although that is not an explicit goal for me.  

The main downsides to building a binary: At this time, I can not open source it; nor publish it, relating to terms of an employment contract.  This means I can only push this binary to hosts I control.  It is possible that there is a future where my binary can be distributed; and if that happens, it will simplify deployment significantly (handling dns, iptables, and http all at once).  It will also provide a way to use just a single IPv6 address instead of two; and to simply the DNS hacks we have.

I will continue to publish the html/javascript, which is principally in maintenance mode right now.  That will continue to support the existing Apache HTTP + Bind9 deployment model.   I'll put in the bug fixes necessary to support those people running test-ipv6.example.com style mirrors, such that they can opt into getting SSL certificates.  

Note that once I offer SSL, the mirrors list and "other sites" list will be different for HTTP users vs HTTPS users.  This is because HTTPS users won't be able to fetch HTTP-only urls on the page.  So, I will at some point start asking people to opt into making SSL available, either for their mirrors, or at least for a set of test URLs.

**HTTP/2 support for test-ipv6.example.com**

At this time, I won't be able to publish the server.  Unless/until Apache offers HTTP/2 support, this is a no-go.  It may be possible for someone who knows nginx to come up with a suitable configuration. If so, please check in with me, and I'll generate whatever configuration makes sense (keeping it up to date with languages).    This template, and perhaps a wiki page upon this project site, would be fantastic if someone wants to contribute.

**What does this mean for mirrors?**

If you operate test-ipv6.example.com (something under your domain), there are no expected actions neccesaryh.

If you operate as "test-ipv6.com" - coordinating with me to accept user traffic for users near your location - I'll be reaching out to ask for a VM that I can manage directly. With my managing the host, I can tackle the HTTPS problem, and the HTTP/2 problem. I'll of course have it configured with your domain, unless you prefer not to.   If my access to the VM is not reasonable or acceptable, I'll understand - but will need to stop sending "test-ipv6.com" to your mirror as I start the transition to HTTPS.

**Timeline**

As this project is not employer sponsored, work on it happens only when I have both free time and free energy.  Nearly all work related to this is not shareable.  This may be done in weeks; it may be months. 


-Jason 
Dec 9, 2017