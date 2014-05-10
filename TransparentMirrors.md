DRAFT - not ready for publishing.

If you’re working at a large ISP with actual deployment.. I’d love to help you set up a transparent mirror (acting as “test-ipv6.com”), to be used by your customers.   It only requires VMs on your dualstack network, plus DNS/ACLs.  For you, it means controlling the user experience using this site; as well as removing any capacity concerns.  For me, it means the same thing.  Win, win.  More info at http://github.com/falling-sky/source/wiki/TransparentMirrors .



[This last bit will mostly move to a wiki page on github.]


If you’re working at a large ISP with actual IPv6 deployment… I’d love to help you set up a private mirror for your customers (based on BGP ASN).  Private in the sense that only your customers will hit it; but it’ll look/feel like mine.  It only requires VMs on your dualstack network, plus DNS/ACLs.  For you, it means controlling the user experience using this site; as well as removing any capacity concerns.  For me, it means the same thing.  Win, win.

Existing regional mirror operators:  If you’re willing to take traffic (transparently, as test-ipv6.com) on behalf of your peering neighbors, let me know.  European operators *may* need to abstain, or at least consult their A29 team, on the consequences of anonymous stats being posted back to the US.  No cookies are used; but I do use web server logs and the database does store browser user agent strings plus test results (ie, “ipv4 only”, “dualstack”, etc).
