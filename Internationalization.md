## Recent notes

In July 2012, IntelliJ added support for internationalization in Scala source files: http://blog.jetbrains.com/scala/2012/07/26/i18n-for-scala/

The old all-strings.txt and strings-not-being-globalized.txt files were removed from the repo but don't have a new home yet. The commit that happened is https://github.com/NetLogo/NetLogo/commit/c86f24cfcc70203a5382071dc6ff13da22bf60d6

## Some old notes

(not sure who the "I" here was, probably Dhrumil?)

* I think, if I've decided not to globalize a string, I should move it to another file just in case. Some strings can just be removed from here though, like strings in comments. So, I'll just be moving over questionable Strings.
* we have to make sure to pick good key names, so that when we are reading the code
  we can have a good idea of what the message is from the key.
* It seems like many if not all of IllegalStateExceptions can be ignored. Not sure yet.
* I'm going to make a distinction between devel error messages and user error messages. User error messages need to be globalized, devel error messages should not be.
* I see this weird comment in the code: "for Errors tab". there is no errors tab. does this mean we can get rid of classDisplayName from just about everywhere?
* looks like we might need to go back through and look for scala """ strings
* lots of strings around importing and exporting that probably dont have to get globalized but we better double check