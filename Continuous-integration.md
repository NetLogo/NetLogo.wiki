## Why CI?

A full build, including recompiling from scratch, and running all tests takes about 30 minutes. NetLogo developers typically run just a subset of the tests during day to day development, because waiting 30 minutes is too long. Having full builds running on a CI server helps give us additional feedback, while taking the load off of our own CPUs.

## Jenkins & Travis

We've been running our own Jenkins instance at Northwestern for several years now, at http://monk2.ccl.northwestern.edu:8080/ .  Information on Jenkins itself is at http://jenkins-ci.org/ .

As of July 2013 we're experimenting with Travis CI as a possible Jenkins replacement. Our builds are here: https://travis-ci.org/NetLogo/NetLogo . Note that our builds run on their servers; it's free for open source projects like ours.

## Travis details

Travis builds all branches in the NetLogo repository automatically, as soon as you push the branch to GitHub. (Feel free to use this to test experimental changes before merging them onto a shared branch, or before submitting a pull request.)

There's a [command line client](https://github.com/travis-ci/travis) in addition to the web interface. Useful commands include `travis branches` and `travis logs`.

### Configuration

The builds are configured by the `.travis.yml` files in the repo root. (The contents of this file may differ from branch to branch, according to that branch's needs.)

Build results can be viewed by anyone. (Authentication to change settings, other than by changing `.travis.yml`, is authenticated via GitHub.)

### Compatibility

Currently Travis offers Oracle Java 7 and OpenJDK 6 and 7, but doesn't offer Oracle Java 6, so we're currently only able to build the `headless` branches (and branches branched off it, like `tortoise`).

## Jenkins details

### Authentication & security

Anyone can look at builds.

To start and stop builds, make configuration changes, and so on, security is configured as described at "Quick and Simple Security" [here](https://wiki.jenkins-ci.org/display/JENKINS/Quick+and+Simple+Security). (Ask a committer for access if it is needed.)

### How?

Jenkins is currently running on monk2.ccl.northwestern.edu under the user tisue, and is started like this:

    /opt/jenkins/jenkins.sh

Jenkins configuration, and all the rest of its files, can be found in:

    /opt/jenkins/jenkins