## Why CI?

A full build, including recompiling from scratch, and running all tests takes about 30 minutes. NetLogo developers typically run just a subset of the tests during day to day development, because waiting 30 minutes is too long. Having full builds running on a CI server helps give us additional feedback, while taking the load off of our own CPUs.

We use Travis for CI, and our builds are here:

 * https://travis-ci.org/NetLogo/NetLogo
 * https://travis-ci.org/NetLogo/Tortoise
 * https://travis-ci.org/NetLogo/Galapagos

Note that our builds run on their servers; it's free for open source projects like ours.

## Compatibility

Currently Travis offers Oracle Java 7 and OpenJDK 6 and 7, but doesn't offer Oracle Java 6, so in the NetLogo repository, we're currently only able to build the `headless` branch and branches derived from it.

We don't currently have a CI solution in places for the `5.0.x` and `master` branches; developers should run the `nightly.sh` script manually. (We used to use Jenkins for this, but it became time-consuming to maintain. If development on these branches becomes more active again, we might resurrect it.)

## Travis details

Travis builds all JDK7-compatible branches in the NetLogo repository automatically, as soon as you push the branch to GitHub. Feel free to use this to test experimental changes before merging them onto a shared branch, or before submitting a pull request.

Travis results for pull requests are automatically added to the pull request's page as soon as they are ready.

There's a [command line client](https://github.com/travis-ci/travis) in addition to the web interface. Useful commands include `travis branches` and `travis logs`.

### Configuration

The builds are configured by the `.travis.yml` files in the repo root. (The contents of this file may differ from branch to branch, according to that branch's needs.)

Build results can be viewed by anyone. (Authentication to change settings, other than by changing `.travis.yml`, is authenticated via GitHub.)
