# Normalizing extension builds across 5.x, 6.0 and headless

Seth writes:

we have extensions chaos w/r/t branching, sbt versions, Travis, etc. would someone like to schedule a work session with me to straighten it out together?

what I have in mind is actually intended to span 5.x, 6.0, and headless. no user-visible changes, not even any third-party-extension-developer-visible changes, just internal changes to how we coordinate all the repos.

I think the change I have in mind will be good groundwork to have in place before anything more radical happens for 6.x

there is a bunch of manual straightening-out to be done, and then I think we also need some additional automation to help prevent chaos from developing again

like a script to run that would run through all of the extensions under the NetLogo organization and verify that there is a 5.x branch (we should get rid of master), that 6.x and headless branches exist (if the extension is supported there), that on all the branches the expected version of sbt is in force, that running tests works, that Travis is enabled, and that the appropriate NetLogo repo or branch has its submodule pointing to the head of the right branch of the extension

that kind of thing

sounds like great fun to straighten out, eh?

no super hurry, and I figure everyone is wiped out right now from 5.2 release stuff
but anyway, I'd like to help with this at some point.

# 6.x extensions plans

(placeholder for Frank)

a relevant ticket is [“ many NetLogo primitives should be moved to extensions”](https://github.com/NetLogo/NetLogo/issues/574)