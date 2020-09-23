There are two tricky parts to building and packaging NetLogo desktop on a Linux VM (Ubuntu, in this case).  One is getting the GitHub share setup correctly.  The other is getting the Oracle JDK 8 registered with the alternatives system so the NetLogo build system sees it.

## VM Shared Folder

The way I've gotten the share to work is by first adding it as a Shared Folder from the VM settings in VirtualBox.  Make it persistent and auto-mounted, but **not** read-only (we're going to build our deploy packages to this folder).  I've never had the auto-mount work quite right.  Reboot your VM (if it's open) and login.

Run `sudo mount -t vboxsf GitHub ~/GitHub` where `GitHub` is the host system's folder your sharing, from the settings.  You should then be able to browse the contents of the `~/GitHub` folder in the VM.  If not, you may have to fiddle with permissions on the folder of the host machine - allow read/write to all users and groups.

You probably won't be able to `touch` anything or otherwise modify files, though.  For that, try running a command with `sudo`, like `sudo touch test.txt`.  If it works, then you can just run `sudo ./sbt` and you're good to go.  If it doesn't work, you may need to fiddle with more permissions on the host system.

I've heard tales that just sharing with NFS is much easier, but I haven't tried it since it didn't look any easier.

## JDK

NetLogo tries to be "smart" about which JDK it uses to build a bundle with.  It uses the `update-alternatives` system to get a list of possible choices for the JDK, specifically looking at the options for the `javapackager` executable.  If you run `update-alternatives --list javapackager` you can see the starting point, but NetLogo does some filtering from there.  If you type `dist/packageLinuxAggregate` in at an sbt console and hit tab, you should see the options available.

Download the Java 8 JDK you want to use, 32 bit and 64 bit.  It'll be something like `jdk-8u202-linux-i586.tar.gz` and `jdk-8u202-linux-x64.tar.gz`.

Extract those folders to your preferred JDK storage location.  You can check the current location of `java` or `javac` on your system and place them alongside the existing JREs or JDKs (if any).

Now they're ready to use, but we have to add them to the alternatives.  Supposing you extracted your JDK to `/usr/lib/jvm/jdk1.8.0_202-32`, you'd run a command like the below to get its `javapackager` added:

```sh
sudo update-alternatives --install /usr/bin/javapackager javapackager /usr/lib/jvm/jdk1.8.0_202-32/bin/javapackager 100 --slave /usr/share/man/man1/javapackager.1 javapackager.1 /usr/lib/jvm/jdk1.8.0_202-32/man/man1/javapackager.1
```

Then reload sbt and try the `dist/packageLinuxAggregate` again to see if your new choice is there.  If things aren't working, double check the output of the `update-alternatives` command and maybe dive into [the code for splitting the values out](https://github.com/NetLogo/NetLogo/blob/c02f4eef094225f74e250b30cdea5b8d8cca77a7/project/JavaPackager.scala#L75-L100) to make sure the JDK folder name you chose works for NetLogo.
