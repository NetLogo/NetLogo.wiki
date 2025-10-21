# Releasing - Mac

## Protips

You will need an [Apple ID account](https://appleid.apple.com/account/home) which is represented below as `your.apple.user@northwestern.edu`.

The `.dmg`-building stuff is Mac-only, so you must be on Mac OS X 10.10+.  In order to sign the applications to get past Gatekeeper or into the App Store, you'll also need the proper signing certificates.  If you can't find anyone who has the certificates you need, get in touch with Rodolfo Vieira or Harlan Wallach at NUAMPS (hint: the certificate you get _must_ be a "Developer ID Application" certificate in order to work).  You will also need your Apple developer account added to the Northwestern University organization in order to submit the package for notarization.

## Tooling

You will need the XCode command line tools for codesigning and notarization.

## Enabling code signing

  * Copy their folder (currently `MacOS-keys-2023-09-28`) to your hard drive
  * Open the app `Keychain Access`
  * In the upper left corner of the App Window under `Keychains` select `login`
  * Unlock the item if necessary
  * From `File Menu`, select `Import Items...`
  * Use the `Chooser` to select `MacOs - Application ID.p12` and enter the required password (available from dev-core)
  * Repeat for `MacOS - Installer.p12`

## Instructions

The command you use will look something like `dist/packageMacAggregate OpenJDK_17.0.2_64`.

Starting in NetLogo 7, we are producing one Mac Intel build (for machines that cannot run a Silicon build) and one Mac Silicon build (which shows much better performance on Silicon machines than Intel/universal builds have). An Intel-based machine must be used for the Intel build, and a Silicon-based machine must be used for the Silicon build. However, both builds can be created on a Silicon Mac, using Rosetta. To do this, first ensure that you have both a Silicon and an Intel version of the JVM installed. Then, set `JAVA_HOME` to the Silicon version, and execute the build as normal. This will produce the Silicon .dmg file. Next, run the command `arch -x86_64 <shell>`. For example, if you're running Zsh, this command would look like `arch -x86_64 /bin/zsh`. In the same terminal session, set `JAVA_HOME` to the Intel version of the JVM, and execute the build as normal. This will produce the Intel .dmg file. Note that the `arch` command restarts the terminal with Rosetta, so the Intel build will take a good bit longer than the Silicon build. Also note that notarization and stapling for both .dmg files can be done in a normal Terminal session, you don't need to use Rosetta for the Intel .dmg file.

## Notarizing

There is a new [macOS notarization process](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution) as of November 2023. If you are familiar with the previous process you may find [this](https://developer.apple.com/documentation/technotes/tn3147-migrating-to-the-latest-notarization-tool) helpful.

The process requires the notarytool, which is available in recent versions of XCode. If you run
`xcrun notarytool` at a terminal prompt and documentation is printed out, notarytool is installed.


```
xcrun notarytool  -u your.apple.user@northwestern.edu --team-id E74ZKF37E6 --password <ApplicationSpecificPassword>
```
The above command will submit the generated macOS package for notarization to apple.  The password prompts for all of these are the "app-specific password for your Apple ID" <ApplicationSpecificPassword>, which you'll need to have generated (see [Apple's documentation for more](https://developer.apple.com/documentation/xcode/notarizing_your_app_before_distribution/customizing_the_notarization_workflow)). The team-id comes from the signing certificates and is Northwestern specific.

This can take a while to complete since the package is around 215 megabytes, so I highly recommend the `--verbose` option to get some status updates.

When following the Apple instructions if your [your Apple ID account page](https://appleid.apple.com/account/home) does not have the option *APP-SPECIFIC PASSWORDS*, it may be because you have not turned on two-factor authentication.

To avoid having to enter your <ApplicationSpecificPassword> for each `xcrun` command you can add it to password keychain as follows:

```
xcrun altool --store-password-in-keychain-item "AC_PASSWORD"  -u your.apple.user@northwestern.edu -p <ApplicationSpecificPassword>
```

Then for many xcrun commands you can add the option `-p "@keychain:AC_PASSWORD"` to include your password. However this can not be used with notarytool submit. For that you need to create a keychain profile using the command

```
xcrun notarytool  -u your.apple.user@northwestern.edu --team-id E74ZKF37E6 --password <ApplicationSpecificPassword>
```
or
```
xcrun notarytool  -u your.apple.user@northwestern.edu --team-id E74ZKF37E6 --password "@keychain:AC_PASSWORD"
```

If this is successful you should get a message

> Success. Credentials validated.

> Credentials saved to Keychain.

> To use them, specify `--keychain-profile "your.apple.user@northwestern.edu"`

Steps for notarization using the keychain profile start here.

```
xcrun notarytool history --keychain-profile "your.apple.user@northwestern.edu" ./dist/target/downloadPages/NetLogo-#.#.#.dmg  --verbose --wait
xcrun stapler staple ./dist/target/downloadPages/NetLogo-#.#.#.dmg
```

The --wait option will not return until notarization is complete (or fails). This approach ensures that the staple step is included. Without the --wait option the submit command will return right away and will return a `<RequestUUID>` you can use with other commands.  You can use that ID to check on the progress with this command:

```
xcrun notarytool info --keychain-profile "your.apple.user@northwestern.edu" <RequestUUID>
```

If you lose the `<RequestUUID>` you can get it through your history:

```
xcrun notarytool history
```

Once the notarization is complete, you should get an email alert.  Otherwise, you'll see the status in the `--notarization-info` command output.

If you haven't already done it should can staple the disk image with the notarization.

```
xcrun stapler staple ./dist/target/downloadPages/NetLogo-#.#.#.dmg
```

Finally, you can validate the notarization of a disk image with this command.  You should see something like `NetLogo-#.#.#.dmg: accepted, source=Notarized Developer ID`.

```
spctl -a -t open --context context:primary-signature -v /path/to/NetLogo-#.#.#.dmg
```

And to check an app:

```
spctl -a -vv /path/to/NetLogo\ #.#.#/NetLogo\ #.#.#.app
```

### Handling Errors in Notarization

If notarization fails you can get specific failure information. The output of

```
xcrun notarytool info --keychain-profile "your.apple.user@northwestern.edu" <RequestUUID>
```

Will include output with a line `LogFileURL: <LogFileURL>` where `<LogFileURL>` may be over 300 characters long.  You can get this output by something like

```
wget -O your/path/notarization-log.json <LogFileURL>
```

This output will contain specific error messages such as  "message": "The binary is not signed.", with associate  "path": entries that locate the source of the error.

### Automating Notarization

In theory the notarization submission could be automated, but many times when we generate macOS packages, we're not doing it for release.  Also, if we put in the effort to automate submission, it'd be even better to automate stapling after notarizing.  As noted above using the --wait option with notarytool submit makes it possible to 'automate' stapling.
