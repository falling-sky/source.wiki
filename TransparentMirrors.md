If you’re ..

*  working at a large ISP
*  doing real IPv6 deployment
*  or considering using “helpdesk.test-ipv6.com” with customers 

I would *love* to help you set up a transparent mirror of "test-IPv6.com".  What this means:

* You provide resources to run the mirror
* I route customers visiting "test-ipv6.com"  to this dedicated mirror, based on your BGP ASN number(s)
* Customer stats still contribute to global "test-ipv6.com" stats

This solves the capacity concerns for me; and provides a better user experience for your customers, since the network is entirely within your control.

The same server _can_, at your discretion, also be given a name such as test-IPv6.example.com (Comcast does this - test-ipv6.comcast.net) - making the mirror useable by anyone who wants to use it intentionally from a foreign network.  

If you're interested, please contact Jason Fesler &lt;jfesler@gigo.com&gt;

Note that if there is a lot of simultaneous interest, I may have to prioritize which mirrors I work on first.  This site is something I do to give to the community; but is not my day job.  As such I really do want to focus on the largest operators that will make a significant difference in helping "test-ipv6.com" both operate well and scale. 

**Existing regional mirror operators**:  If you’re willing to take traffic (transparently, as test-ipv6.com) on behalf of your peering neighbors, let me know.

* When ran transparently, the user's stats are sent from the users browser to my server in the US
  * Web server logs store IP address
  * Database stores the user's browser info and the summary of the test results
  * Cookies are not used
  * EU companies should consider talking to their Article 29 lawyer/solicitor before proceeding.
* I'll need the list of your peer's ASNs
* And we'll need to add another virtual host to your existing mirror.

-jason fesler &lt;jfesler@test-IPv6.com&gt;