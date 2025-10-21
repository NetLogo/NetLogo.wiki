# Releasing - Linux

## Protips

The Linux build no longer uses the digital pox that is `update-alternatives`.  This is very good news.  Use `.jdks.yaml` instead.

You need to produce both 32-bit and 64-bit builds, and that can be done using a single machine, but requires using a 32-bit and a 64-bit JDK, respectively.  OpenJDK is cool, but they don't provide 32-bit JDKs anymore, so you have to get your 32-bit JDK from elsewhere (e.g. Liberica).

## Tooling

In order to run Liberica's `jpackage`, your system needs to be able to run i386 binaries, which can be accomplished with these commands:

```sh
dpkg --add-architecture i386
apt update
apt install libc6:i386 libncurses6:i386 libstdc++6:i386 zlib1g-dev:i386
```

(Whether your need `libcurses5` or `libcurses6` will depend on the OS version.  The versions of the other libraries are, naturally, also subject to change.)

## Instructions

Your command will look something like `dist/packageLinuxAggregate OpenJDK_17.0.2_64`.  

## Testing

Even once you have a 32-bit NetLogo build, you won't be able to run it on a 64-bit Linux operating system.  So one quick test that your build was a success is to try to launch the 32-bit NetLogo executable.  If it actually launches, you messed up.  Additionally, you should extract each build and run `stat lib/runtime/lib/libawt.so` on its contents.  For a 32-bit build, the output will look something like:

> ELF 32-bit LSB shared object, Intel 80386 [...]

On a 64-bit build, the output will be more like:

> ELF 64-bit LSB shared object, x86-64 [...]

This is a quick way to verify that the builds are for the architectures that they claim to be.  The best way, however, is to run them.