Jenkins is a continuous integration system that we use to test NetLogo. More information about it is here: http://jenkins-ci.org/.

http://monk2.ccl.northwestern.edu:8080/ is our Jenkins instance.

## Why?

A full build, including recompiling from scratch, and running all tests takes about 40 minutes. NetLogo developers typically run just a subset of the tests during day to day development, because waiting 40 minutes is too long. Having full builds running on Jenkins helps give us additional feedback, while taking the load off of our own CPUs.

## Authentication & security

Anyone can look at builds.

To start and stop builds, make configuration changes, and so on, security is configured as described at "Quick and Simple Security" [here](https://wiki.jenkins-ci.org/display/JENKINS/Quick+and+Simple+Security). (Ask a committer for access if it is needed.)

## How?

Jenkins is currently running on monk2.ccl.northwestern.edu under the user tisue, and is started like this:

    /opt/jenkins/jenkins.sh

Jenkins configuration, and all the rest of its files, can be found in:

    /opt/jenkins/jenkins
