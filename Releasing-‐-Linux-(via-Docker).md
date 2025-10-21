# Release Speedrun - Linux (via Docker)

## Instructions

The process of making a build for Linux can be done with just a few commands:

```sh
export NL_BUILD_VERSION=# some version number; for example: 7.0.0-beta2
cd dist/docker/linux/
sudo -E ./host.sh
```

The bulk of the magic happens within a Docker container, where a development environment is constructed from a clean image of Ubuntu, and, after about 15-20 minutes, produces a pair of 32-bit and 64-bit `.tgz` files that can be shipped for a release.

## Portability

`host.sh` is written with the assumption that it is being run in `dash`, with access to `apt`, but the sibling script (`container.sh`) just requires Docker and an image of a particular version of Ubuntu (see `host.sh` for *which* version), so `host.sh` equivalents for other platforms are welcome and can be made with relatively little effort (compared to the work that `container.sh` is doing).

## Upgrading container's Ubuntu version

As of 2025, the Docker version uses Ubuntu 20.  Should you ever decide to update the Ubuntu version for the container, you might run into issues.  The docs are currently generated used Puppeteer, which tries to run Chrome in a sandbox, in a way that violates a security policy for AppArmor (present in Ubuntu 23.10+).  See [here](https://chromium.googlesource.com/chromium/src/+/main/docs/security/apparmor-userns-restrictions.md) for instructions of how to deal with this.

One developer solved the problem locally by running the below script to add a security policy exception:

```
#! /bin/bash

export CHROMIUM_BUILD_PATH=<USER HOME>/.cache/puppeteer/chrome/**/chrome

cat | sudo tee /etc/apparmor.d/chrome-dev-builds <<EOF
abi <abi/4.0>,
include <tunables/global>

profile chrome $CHROMIUM_BUILD_PATH flags=(unconfined) {
  userns,
  include if exists <local/chrome>
}
EOF

sudo service apparmor reload
```

Plug in your own value for `<USER HOME>`; in the Docker container, it would probably be `/root`.

