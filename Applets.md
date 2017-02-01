# NetLogo applet information

**NOTE** As of NetLogo 6, Applets are no longer supported. User's looking for web-based model distribution should consider [NetLogo Web](http://netlogoweb.org/) instead.

## The short version

__Applets are dead.__ They should no longer be used.

Model authors should no longer publish NetLogo applets, and model users should no longer run them. All users should disable applet support in their web browsers.

You have two choices:

* __Use the NetLogo desktop application.__ This is the most fully-featured way to write and run NetLogo models.

* __Try our new web-based solution, NetLogo Web.__ NetLogo Web is our replacement for NetLogo applets. [Try it](http://netlogoweb.org), or [read this](http://netlogoweb.org/info) if you have questions. You can also "Save As NetLogo Web..." from the NetLogo file menu.

## The long version

### Applets are dead.

Java applets (such as the NetLogo applet) have been a dying for more than a decade now, from a variety of causes:

 * Poor quality, especially long load times
 * Lack of investment from Oracle (the maker of the Java Virtual Machine)
 * Competition from other solutions for dynamic web content (Flash, Ajax, JavaScript, and so on)
 * Lack of support for applets on popular mobile operating systems (iOS and Android)
 * Security issues (especially the series of serious security issues with applets discovered starting in 2012)

### They should no longer be used.

Computer security experts, including the U.S. Department of Homeland Security, now advise all users to disable applet support in their browsers.

The death blow came in January 2014 when Oracle shipped Java Update 51, which disables support for unsigned applets by default.

### Model authors should no longer publish NetLogo applets.

Existing applets may be left online, but users should be warned that they probably won't work and trying to make them work is not recommended. (This is the approach are we taking on the NetLogo website itself.)

The situation is surely unpleasant and difficult for applet authors, but it is out of the NetLogo team's control.

### All users should disable applet support in their web browsers.

Updating to the latest Java is sufficient to accomplish this, because Update 51 disables unsigned applets.

## FAQ

### I'm not worried about security. Can I run NetLogo applets if I really want to?

Yes, you can — at least for the time being! — by altering the Java security settings on your machine.

The details on how to do this vary from system to system. See [Oracle's documentation](http://www.java.com/en/download/help/jcp_security.xml) on how to access the Java Control Panel's "Security" tab, where you can adjust the overall security level or add security exception URLs.

Another possibility is to install an older version of Java (older than Java 7 Update 51).

These options should not be taken lightly. Oracle ships Java with strict default security settings to protect users from attack.

### Why does it matter if an applet is signed or unsigned?

Signing an applet requires purchasing and registering a signing certificate from a recognized authority. The idea is that criminals won't be willing to do that, because then their malicious code could be traced back to them.

### Why can't the NetLogo team published a signed version of the NetLogo applet?

We can only sign and vouch for our own code.  A NetLogo applet is a mixture: we made NetLogo, but you made your  model. We can't sign code we didn't write and can't vouch for.

### Can I sign my own NetLogo applet?

Perhaps, if you are brave. Doing so is far from easy.

You will need access to a code-signing certificate from a root certificate authority. Perhaps your organization already owns such a certificate? If so, you may be able to get permission to use it. If not, you'll need to purchase one, which costs money and takes time; the application process is not trivial.
 
Even once you have the certificate, producing a signed NetLogo applet will involve confronting some technical challenges. See [Oracle's overview](http://www.oracle.com/technetwork/java/javase/tech/java-code-signing-1915323.html); there is plenty of additional information out there on the web. If you need specific technical information about NetLogo in order to make it work, we (the NetLogo team) may be able to assist you. We know NetLogo inside and out, but we are not experts on certificates and signing.

Best of luck.

![Duke](http://cl.ly/image/113R1L3y2E1F/Screen%20Shot%202014-02-25%20at%2010.02.36%20PM.png)