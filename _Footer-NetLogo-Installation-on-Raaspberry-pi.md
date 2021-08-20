## Netlogo on Java 9-Raspbian OpenJDK (not Oracle Java 1.8 or 8)
uname -m
armv7l   ; not any 64 bit
So I downloaded NetLogo-6.2.0-32.tgz, untarred into NetLogo-6.2.0 directory (tar -xvzf NetLogo-6.2.0-32.tgz extracts to "NetLogo 6.2.0" but renamed it)

NetLogo-6.2.0>java -version
openjdk version "9-Raspbian"
OpenJDK Runtime Environment (build 9-Raspbian+0-9b181-4bpo9rpt1)
OpenJDK Server VM (build 9-Raspbian+0-9b181-4bpo9rpt1, mixed mode)

The installed Java is not that of Oracle “1.8” but the  9-Raspbian   an OpenJDK version. 
To first try on Java 9-Raspbian, recreated the netlogo.sh with X.Y.Z as 6.2.0.
In .bash_aliases added
alias netlogo='/home/pi/Downloads/NetLogo-6.2.0/netlogo.sh'

Now > netlogo
comes up with the interface. I ran the Wolf-Sheep-Grass simulation. It works! 