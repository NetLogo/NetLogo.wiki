NetLogo Desktop extensions can be written in Java or Scala. This page documents the steps needed to set up your development environment, which can be used without modification to create an extension using either language.

## Dependencies

### SBT

NetLogo uses SBT to manage dependencies and build the source code, so for compatibility and ease of setup we recommend that extension authors use SBT as well. If you are already familiar with an equivalent build tool such as Maven or Gradle, you are welcome to use it instead, but you won't be able to reuse any of the build code from existing extensions.

You can download SBT using [this link](https://github.com/sbt/sbt/releases/download/v1.12.12/sbt-1.12.12.zip). After downloading, extract the archive and move it to any location of your choosing. To make sure your computer can find SBT when you try to use it, you'll need to add it to your system PATH. To do this, follow the steps below for your operating system:

<u>Windows</u>

Open the Start menu and search for "environment variables". You should see an option that reads "Edit the system environment variables". Click on it, then click on "Environment variables" at the bottom right of the dialog. Under the section titled "System variables", search for the entry called "Path", and double-click on it to edit it. Click the "New" button at the top right of the dialog to add a new entry, then enter the full path to the `bin` directory inside of your SBT installation. For example, if you chose to place SBT in Program Files, the entry would look like `C:\Program Files\sbt\bin`. Make sure to use backslashes as path separators here, per Windows convention.

<u>Mac/Linux</u>

Using your preferred text editor, open your shell profile (eg. `~/.bashrc` for Bash, `~/.zshrc` for Zsh). Add the following line at the bottom of the file: `export PATH=$PATH:<sbt>/bin`, where `<sbt>` is the path to your SBT installation. For example, if you chose to place SBT in your home directory, this line would look like `export PATH=$PATH:~/sbt/bin`.

### Java

NetLogo runs on Java 17, which can be found at one of the following links, based on your OS/platform:

- [Windows](https://download.java.net/java/GA/jdk17.0.2/dfd4a8d0985749f896bed50d7138ee7f/8/GPL/openjdk-17.0.2_windows-x64_bin.zip)
- [Mac (Intel)](https://download.java.net/java/GA/jdk17.0.2/dfd4a8d0985749f896bed50d7138ee7f/8/GPL/openjdk-17.0.2_macos-x64_bin.tar.gz)
- [Mac (Silicon)](https://download.java.net/java/GA/jdk17.0.2/dfd4a8d0985749f896bed50d7138ee7f/8/GPL/openjdk-17.0.2_macos-aarch64_bin.tar.gz)
- [Linux](https://download.java.net/java/GA/jdk17.0.2/dfd4a8d0985749f896bed50d7138ee7f/8/GPL/openjdk-17.0.2_linux-x64_bin.tar.gz)

After downloading, extract the archive and move it to any location of your choosing. To ensure that SBT can find your installation of Java, you'll need to set the JAVA_HOME environment variable. To do this, follow the steps below for your operating system:

<u>Windows</u>

Follow the steps in the previous section until you get to the Environment Variables dialog. Under the section titled "System variables", click the "New" button to create a new environment variable. Name it JAVA_HOME, and set its value to the path to your Java 17 installation. For example, if you chose to place Java in Program Files, the value would look like `C:\Program Files\jdk-17.0.2`.

<u>Mac</u>

As in the previous section, open your shell profile. Add the following line at the bottom of the file: `export JAVA_HOME=<java>/Contents/Home`, where `<java>` is the path to your Java installation. For example, if you chose to place Java in your home directory, this line would look like `export JAVA_HOME=~/jdk-17.0.2.jdk/Contents/Home`.

<u>Linux</u>

As in the previous section, open your shell profile. Add the following line at the bottom of the file: `export JAVA_HOME=<java>`, where `<java>` is the path to your Java installation. For example, if you choose to place Java in your home directory, this line would look like `export JAVA_HOME=~/jdk-17.0.2`.

### NetLogo

The latest release of NetLogo Desktop as of the creation of this section of the wiki is NetLogo 7.0.4, which can be found [here](https://www.netlogo.org/download). Make sure you have this version installed before continuing.