# NetLogo applet information

## The short version

Java applets are dead technology. They should no longer be used.

Model authors should no longer publish NetLogo applets, and model users should no longer run them. All users should disable applet support in their web browsers.

For now the only recommended way to run a NetLogo model is to download the NetLogo desktop application and open it there.

Eventually we (the NetLogo team) will replace the NetLogo applet with an alternate JavaScript/HTML5-based solution, but it isn't ready yet.

## The long version

### Java applets are dead technology.

Applets have been a dying for more than a decade now, from a variety of causes:

 * Poor quality, especially long load times
 * Lack of investment from Oracle (the maker of the Java Virtual Machine)
 * Competition from other solutions for dynamic web content (Flash, Ajax, JavaScript, and so on)
 * Lack of support for applets on popular mobile operating systems (iOS and Android)
 * Security issues (especially the series of serious security issues with applets discovered in 2012 and 2013)

### They should no longer be used.

Computer security experts, including the U.S. Department of Homeland Security, now advise all users to disable applet support in their browsers.

The death blow came in January 2014 when Oracle shipped Java Update 51, which disables support for unsigned applets by default.

### Model authors should no longer publish NetLogo applets.

Existing applets may be left on line, but users should be warned that running them is not recommended. (This is the approach are we taking on the NetLogo website itself.)

### All users should disable applet support in their web browsers.

Updating to the latest Java is sufficient to accomplish this, because Update 51 disables unsigned applets.

## FAQ

### Why can't the NetLogo team published a signed version of the NetLogo applet?

We can only sign and vouch for our own code.  A NetLogo applet is a mixture: we made NetLogo, but you made your  model. We can't sign your code for yuo.

### When will your replacement for applets be ready?

We're working on it as hard as we can. We want this as much as you do! But we can't promise a particular timetable.

We are seeking additional funding to speed up development. Please contact [Uri Wilensky](mailto:uri@northwestern.edu) if you can help.

We are also seeking participation from interested open-source developers. See the [Tortoise repo](https://github.com/NetLogo/NetLogo/wiki/Tortoise) for details. (Tortoise is the code name for our applet replacement project.)
