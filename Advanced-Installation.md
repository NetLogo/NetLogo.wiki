This page gives some examples of advanced NetLogo installations. It is intended primarily for system administrators or power users.

## Windows

### Installation via msiexec

NetLogo (version 5.3.1 and later) can be installed in Windows either with or without desktop shortcuts. To install without desktop shortcuts, use:

```
msiexec.exe /i C:\Path\to\NetLogo.msi ALLUSERS=1 ADDLOCAL=BaseInstall
```

To install with Desktop shortcuts, use:

```
msiexec.exe /i C:\Path\to\NetLogo.msi ALLUSERS=1 ADDLOCAL=Shortcuts
```

The MSI installer was added in NetLogo 5.3 and we're still in the process of tweaking it to get it "just right". Please create a GitHub issue or email bugs@ccl.northwestern.edu if you encounter problems with the MSI installer.

## Mac OS X

### Command Line installation

* Obtain the URL for the latest NetLogo DMG from the CCL website.
* `curl -O <NetLogo.dmg URL>`
* `sudo hdiutil attach NetLogo-<Version>.dmg`
* `cp /Volumes/NetLogo <Version> /Applications` (may need to use sudo)

### Brew Cask (unsupported)

There is a brew cask available for NetLogo.
It can be installed by running `brew cask install NetLogo`.
Note that this cask is *not* officially supported by the CCL and may not be up-to-date with the latest version of NetLogo.

## Linux

### Command Line installation

* Obtain the URL for the latest NetLogo.tgz from the CCL website. Such as http://ccl.northwestern.edu/netlogo/6.0.4/NetLogo-6.0.4-64.tgz
* `wget NetLogo.tgz`
* `tar -xzf NetLogo.tgz`