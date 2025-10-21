# Releasing - Mac

## Protips

You will need an [Apple ID account](https://appleid.apple.com/account/home) which is represented below as `your.apple.user@northwestern.edu`.

The `.dmg`-building stuff is Mac-only, so you must be on Mac OS X 10.10+.  In order to sign the applications to get past Gatekeeper or into the App Store, you'll also need the proper signing certificates.  If you can't find anyone who has the certificates you need, get in touch with Rodolfo Vieira or Harlan Wallach at NUAMPS (hint: the certificate you get _must_ be a "Developer ID Application" certificate in order to work).  You will also need your Apple developer account added to the Northwestern University organization in order to submit the package for notarization.

## Tooling

You will need the XCode command line tools for codesigning and notarization.

## Setting up code signing

  * Copy their folder (Currently “MacOS-keys-2023-09-28”) to your hard drive
  * Open the app `Keychain Access`
  * In the upper left corner of the App Window under `Keychains` select `login`
  * Unlock the item if necessary
  * From `File Menu`, select `Import Items...`
  * Use the `Chooser` to select `MacOs - Application ID.p12` and enter the required password (available from dev-core)
  * Repeat for `MacOS - Installer.p12`

## Instructions

The command you use will look something like `dist/packageMacAggregate OpenJDK_17.0.2_64`.

Starting in NetLogo 7, we are producing one Mac Intel build (for machines that cannot run a Silicon build) and one Mac Silicon build (which shows much better performance on Silicon machines than Intel/universal builds have). An Intel-based machine must be used for the Intel build, and a Silicon-based machine must be used for the Silicon build. However, both builds can be created on a Silicon Mac, using Rosetta. To do this, first ensure that you have both a Silicon and an Intel version of the JVM installed. Then, set `JAVA_HOME` to the Silicon version, and execute the build as normal. This will produce the Silicon .dmg file. Next, run the command `arch -x86_64 <shell>`. For example, if you're running Zsh, this command would look like `arch -x86_64 /bin/zsh`. In the same terminal session, set `JAVA_HOME` to the Intel version of the JVM, and execute the build as normal. This will produce the Intel .dmg file. Note that the `arch` command restarts the terminal with Rosetta, so the Intel build will take a good bit longer than the Silicon build. Also note that notarization and stapling for both .dmg files can be done in a normal Terminal session, you don't need to use Rosetta for the Intel .dmg file.