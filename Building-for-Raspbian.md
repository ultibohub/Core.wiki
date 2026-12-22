### Introduction

------------------------------------------------------------------------

<span style="color: red">**Note: All of the steps described below and
more including building the Lazarus IDE and Ultibo tools are now handled automatically by the installer script for Linux, simply download the script from the [Ultibo downloads](https://ultibo.org/download/) page and follow the instructions. The installer script has been tested with many Linux distributions and platforms including the latest Ubuntu, Raspbian and Debian for x86, x86_64, arm and aarch64**

Ultibo core is currently made available as a Windows installer download
as well as various Windows tools, however there is nothing specific
about the source code or modifications to Free Pascal that are dependent on Windows and some may choose to use it on other platforms such as Linux or Mac. While we are currently unable to provide prepackaged installations for Linux in the form of DEB or RPM files we have created a set of instructions for building the necessary items from source in order to provide similar functionality to the Windows platform.

Please note that because these instructions require you to build all of
the components from source and possibly install additional packages onto your Linux installation you should be familiar with using the command line and confident with the tools available. These instructions are fully tested and proven to work, however we cannot provide support for individual cases if you experience issues in completing the steps below.

### Prerequisites

------------------------------------------------------------------------

The instructions below detail the process of building both the modified
Free Pascal compiler and the Ultibo RTL in order to create a working
configuration that allows developing Ultibo applications.

This process was last tested using the latest Raspbian Bullseye (32-bit
only) from the [Raspberry Pi operating system images](https://www.raspberrypi.com/software/operating-systems/) page,
at the time of writing this has a release date of April 4th 2022 however it is possible that later or earlier versions may also work.

In order to avoid any conflict with official FPC releases these
instructions install all components into a folder within your home
directory, if you follow these instructions the Ultibo version of Free
Pascal as well as the RTL and sources will be located in the
`/home/pi/ultibo/core` folder.

Compiling the Ultibo edition of Free Pascal requires using the official
3.2.4 release version as the starting point, these instructions will NOT
work if you start with version 3.0.2 or any other version. Fortunately
the FPC team provide a precompiled download of FPC 3.2.4 which can be
obtained from the [download](http://www.freepascal.org/download.var)
page and installed using the provided instructions.

### Building Free Pascal (Ultibo Edition)

------------------------------------------------------------------------

Assuming you have a working FPC 3.2.4 installation as discussed above,
you can now proceed with the first stage of the process which is to
build a Raspbian native version of the Ultibo edition of FPC.

These instructions assume that FPC 3.2.4 from the official download was
installed to:

`/usr/local/bin/fpc`

If you are using another version or installed it to your home folder
instead then you may need to temporarily add it to the path so it is
used in preference to any official version, by default you can do
something like this to add the appropriate folder to the path
temporarily:

`export PATH=/home/pi/fpc-3.2.4/bin:$PATH`


You should now download the sources of the FreePascal Ultibo edition from [GitHub](https://github.com/ultibohub/FreePascal/tree/ultibo-3.2.4) and unzip the contents to the folder:

 `/home/pi/ultibo/core/fpc`

After extracting the files rename the folder `FreePascal-ultibo-3.2.4` to `source` so the contents of the zip will be in `/home/pi/ultibo/core/fpc/source`


Now download the source of Ultibo core from [GitHub](https://github.com/ultibohub/Core) and extract the `ultibo` folder to the location:

 `/home/pi/ultibo/core/fpc/source/rtl`

And extract the `ultibounits` folder to the location:

 `/home/pi/ultibo/core/fpc/source/packages`

And finally extract the `units` folder to the location:

 `/home/pi/ultibo/core/fpc/lib/fpc/3.2.4`

Once this is done, open a terminal window and change to the folder containing the Ultibo sources:

 `cd /home/pi/ultibo/core/fpc/source`

Do the following steps in order, checking that each was completed successfully before continuing:

 `make distclean`

 `make all OPT=-dFPC_ARMHF`

 `make install OPT=-dFPC_ARMHF PREFIX=/home/pi/ultibo/core/fpc`

Once those steps have completed you should now have a Raspbian native version of the FPC Ultibo edition. Copy it to the `bin` directory as follows so we can find it later:

 `cp /home/pi/ultibo/core/fpc/source/compiler/ppcarm /home/pi/ultibo/core/fpc/bin/ppcarm`

Run the following to check that it shows as version 3.2.4 and lists `ultibo` under the supported targets.

 `/home/pi/ultibo/core/fpc/bin/fpc -i `

Use `fpcmkcfg` to create our default configuration file like this:

 `/home/pi/ultibo/core/fpc/bin/fpcmkcfg -d basepath=$HOME/ultibo/core/fpc/lib/fpc/3.2.4 -o /home/pi/ultibo/core/fpc/bin/fpc.cfg`

### Installing the arm-none-eabi Toolchain

------------------------------------------------------------------------

You may wonder why a toolchain is required when Raspbian runs native on
the Raspberry Pi and therefore we are not cross compiling to create our
Ultibo applications, the reasons are many but simply the tools included
with Linux are configured for Linux specific settings which are not
suitable for bare metal development.

On Raspbian Bullseye the arm-none-eabi tools are available as a package
which can be installed like this:

`sudo apt-get install -y binutils-arm-none-eabi`

Once completed we can move on to building the Ultibo RTL.

### Building the Ultibo RTL

------------------------------------------------------------------------

The Ultibo RTL comes in 2 versions, one for ARMv6 which works on the
Raspberry Pi A/B/A+/B+/Zero and another for ARMv7 which only works on
Raspberry Pi 2B and 3B. These instructions allow for both to exist in
different folders so you can have both versions available. If you choose
not to build one or the other simply skip the relevant steps, you will
need to perform this process each time you download an updated copy of
the Ultibo RTL.

**Ultibo RTL for ARMv7**

Open a new terminal window (NOT the one you used above !!) and change to
the `source` folder

`cd /home/pi/ultibo/core/fpc/source`

Export the path to our FPC 3.2.4 Ultibo edition:

`export PATH=/home/pi/ultibo/core/fpc/bin:$PATH`

Build the ARMv7 RTL as follows, checking that each step was successful before continuing:

 `make rtl_clean CROSSINSTALL=1 OS_TARGET=ultibo CPU_TARGET=arm SUBARCH=armv7a BINUTILSPREFIX=arm-none-eabi- FPCFPMAKE=/home/pi/ultibo/core/fpc/bin/fpc CROSSOPT="-CpARMV7A -CfVFPV3 -CIARM -CaEABIHF -OoFASTMATH" FPC=/home/pi/ultibo/core/fpc/bin/fpc`

 `make rtl OS_TARGET=ultibo CPU_TARGET=arm SUBARCH=armv7a BINUTILSPREFIX=arm-none-eabi- FPCFPMAKE=/home/pi/ultibo/core/fpc/bin/fpc CROSSOPT="-CpARMV7A -CfVFPV3 -CIARM -CaEABIHF -OoFASTMATH" FPC=/home/pi/ultibo/core/fpc/bin/fpc`

 `make rtl_install CROSSINSTALL=1 BINUTILSPREFIX=arm-none-eabi- FPCFPMAKE=/home/pi/ultibo/core/fpc/bin/fpc CROSSOPT="-CpARMV7A -CfVFPV3 -CIARM -CaEABIHF -OoFASTMATH" OS_TARGET=ultibo CPU_TARGET=arm SUBARCH=armv7a FPC=/home/pi/ultibo/core/fpc/bin/fpc INSTALL_PREFIX=/home/pi/ultibo/core/fpc INSTALL_UNITDIR=/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/rtl`


**Packages for ARMv7**

Open a new terminal or continue with the one used to build the RTL, change to the `source` folder and ensure the path is updated:

 `cd /home/pi/ultibo/core/fpc/source`

 `export PATH=/home/pi/ultibo/core/fpc/bin:$PATH`

Build the ARMv7 Packages using the following commands:

`make rtl_clean CROSSINSTALL=1 OS_TARGET=ultibo CPU_TARGET=arm SUBARCH=armv7a BINUTILSPREFIX=arm-none-eabi- FPCFPMAKE=/home/pi/ultibo/core/fpc/bin/fpc CROSSOPT="-CpARMV7A -CfVFPV3 -CIARM -CaEABIHF -OoFASTMATH" FPC=/home/pi/ultibo/core/fpc/bin/fpc`

`make packages_clean CROSSINSTALL=1 OS_TARGET=ultibo CPU_TARGET=arm SUBARCH=armv7a BINUTILSPREFIX=arm-none-eabi- FPCFPMAKE=/home/pi/ultibo/core/fpc/bin/fpc CROSSOPT="-CpARMV7A -CfVFPV3 -CIARM -CaEABIHF -OoFASTMATH" FPC=/home/pi/ultibo/core/fpc/bin/fpc`

`make packages OS_TARGET=ultibo CPU_TARGET=arm SUBARCH=armv7a BINUTILSPREFIX=arm-none-eabi- FPCFPMAKE=/home/pi/ultibo/core/fpc/bin/fpc CROSSOPT="-CpARMV7A -CfVFPV3 -CIARM -CaEABIHF -OoFASTMATH -Fu/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/rtl" FPC=/home/pi/ultibo/core/fpc/bin/fpc`

`make packages_install CROSSINSTALL=1 BINUTILSPREFIX=arm-none-eabi- FPCFPMAKE=/home/pi/ultibo/core/fpc/bin/fpc CROSSOPT="-CpARMV7A -CfVFPV3 -CIARM -CaEABIHF -OoFASTMATH" OS_TARGET=ultibo CPU_TARGET=arm SUBARCH=armv7a FPC=/home/pi/ultibo/core/fpc/bin/fpc INSTALL_PREFIX=/home/pi/ultibo/core/fpc INSTALL_UNITDIR=/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/packages`

**Ultibo RTL for ARMv6**

The process for the ARMv6 RTL is very similar but there are many
differences in the parameters, careful you don't use the wrong ones.

Open a new terminal window and change to the `source` folder

`cd /home/pi/ultibo/core/fpc/source`

Export the path to our FPC 3.2.4 Ultibo edition:

`export PATH=/home/pi/ultibo/core/fpc/bin:$PATH`

Build the ARMv6 RTL as follows, checking that each step was successful before continuing:

 `make rtl_clean CROSSINSTALL=1 OS_TARGET=ultibo CPU_TARGET=arm SUBARCH=armv6 BINUTILSPREFIX=arm-none-eabi- FPCFPMAKE=/home/pi/ultibo/core/fpc/bin/fpc CROSSOPT="-CpARMV6 -CfVFPV2 -CIARM -CaEABIHF -OoFASTMATH" FPC=/home/pi/ultibo/core/fpc/bin/fpc`

 `make rtl OS_TARGET=ultibo CPU_TARGET=arm SUBARCH=armv6 BINUTILSPREFIX=arm-none-eabi- FPCFPMAKE=/home/pi/ultibo/core/fpc/bin/fpc CROSSOPT="-CpARMV6 -CfVFPV2 -CIARM -CaEABIHF -OoFASTMATH" FPC=/home/pi/ultibo/core/fpc/bin/fpc`

 `make rtl_install CROSSINSTALL=1 BINUTILSPREFIX=arm-none-eabi- FPCFPMAKE=/home/pi/ultibo/core/fpc/bin/fpc CROSSOPT="-CpARMV6 -CfVFPV2 -CIARM -CaEABIHF -OoFASTMATH" OS_TARGET=ultibo CPU_TARGET=arm SUBARCH=armv6 FPC=/home/pi/ultibo/core/fpc/bin/fpc INSTALL_PREFIX=/home/pi/ultibo/core/fpc INSTALL_UNITDIR=/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv6-ultibo/rtl`


**Packages for ARMv6**

Open a new terminal or continue with the one used to build the RTL, change to the `source` folder and ensure the path is updated:

 `cd /home/pi/ultibo/core/fpc/source`

 `export PATH=/home/pi/ultibo/core/fpc/bin:$PATH`

Build the ARMv6 Packages as follows:

`make rtl_clean CROSSINSTALL=1 OS_TARGET=ultibo CPU_TARGET=arm SUBARCH=armv6 BINUTILSPREFIX=arm-none-eabi- FPCFPMAKE=/home/pi/ultibo/core/fpc/bin/fpc CROSSOPT="-CpARMV6 -CfVFPV2 -CIARM -CaEABIHF -OoFASTMATH" FPC=/home/pi/ultibo/core/fpc/bin/fpc`

`make packages_clean CROSSINSTALL=1 OS_TARGET=ultibo CPU_TARGET=arm SUBARCH=armv6 BINUTILSPREFIX=arm-none-eabi- FPCFPMAKE=/home/pi/ultibo/core/fpc/bin/fpc CROSSOPT="-CpARMV6 -CfVFPV2 -CIARM -CaEABIHF -OoFASTMATH" FPC=/home/pi/ultibo/core/fpc/bin/fpc`

`make packages OS_TARGET=ultibo CPU_TARGET=arm SUBARCH=armv6 BINUTILSPREFIX=arm-none-eabi- FPCFPMAKE=/home/pi/ultibo/core/fpc/bin/fpc CROSSOPT="-CpARMV6 -CfVFPV2 -CIARM -CaEABIHF -OoFASTMATH -Fu/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv6-ultibo/rtl" FPC=/home/pi/ultibo/core/fpc/bin/fpc`

`make packages_install CROSSINSTALL=1 BINUTILSPREFIX=arm-none-eabi- FPCFPMAKE=/home/pi/ultibo/core/fpc/bin/fpc CROSSOPT="-CpARMV6 -CfVFPV2 -CIARM -CaEABIHF -OoFASTMATH" OS_TARGET=ultibo CPU_TARGET=arm SUBARCH=armv6 FPC=/home/pi/ultibo/core/fpc/bin/fpc INSTALL_PREFIX=/home/pi/ultibo/core/fpc INSTALL_UNITDIR=/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv6-ultibo/packages`

### Creating the Configuration files

------------------------------------------------------------------------

To allow switching between ARMv6 and ARMv7 the Ultibo installation
includes configuration files that are passed to FPC to specify certain
parameters for each model, you can easily create these for Raspbian as
well like this.

Open a terminal window and change to the location where FPC Ultibo
edition is installed:

`cd /home/pi/ultibo/core/fpc/bin`

Create a new `rpi.cfg` file:

`nano rpi.cfg`

And paste these lines into the file:

`#`\
`# Raspberry Pi (A/B/A+/B+/Zero/ZeroW) specific config file`\
`#`\
`-CfVFPV2`\
`-CIARM`\
`-CaEABIHF`\
`-OoFASTMATH`\
`-dRPI`\
`-dBCM2708`\
`-XParm-none-eabi-`\
`-Fu/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv6-ultibo/rtl`\
`-Fu/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv6-ultibo/packages`\
`-Fl/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv6-ultibo/lib`\
`-Fl/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv6-ultibo/lib/vc4`

Save the file and do the same for the `rpi2.cfg`, `rpi3.cfg`, `rpi4.cfg`
and `qemuvpb.cfg` files:

Contents of rpi2.cfg

`#`\
`# Raspberry Pi 2B specific config file`\
`#`\
`-CfVFPV3`\
`-CIARM`\
`-CaEABIHF`\
`-OoFASTMATH`\
`-dRPI2`\
`-dBCM2709`\
`-XParm-none-eabi-`\
`-Fu/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/rtl`\
`-Fu/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/packages`\
`-Fl/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/lib`\
`-Fl/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/lib/vc4`

Contents of rpi3.cfg

`#`\
`# Raspberry Pi 3B/3B+/3A+/CM3/Zero2W specific config file`\
`#`\
`-CfVFPV3`\
`-CIARM`\
`-CaEABIHF`\
`-OoFASTMATH`\
`-dRPI3`\
`-dBCM2710`\
`-XParm-none-eabi-`\
`-Fu/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/rtl`\
`-Fu/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/packages`\
`-Fl/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/lib`\
`-Fl/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/lib/vc4`

Contents of rpi4.cfg

`#`\
`# Raspberry Pi 4B/400/CM4 specific config file`\
`#`\
`-CfVFPV3`\
`-CIARM`\
`-CaEABIHF`\
`-OoFASTMATH`\
`-dRPI4`\
`-dBCM2711`\
`-XParm-none-eabi-`\
`-Fu/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/rtl`\
`-Fu/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/packages`\
`-Fl/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/lib`\
`-Fl/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/lib/vc4`

Contents of qemuvpb.cfg

`#`\
`# QEMU VersatilePB specific config file`\
`#`\
`-CfVFPV3`\
`-CIARM`\
`-CaEABIHF`\
`-OoFASTMATH`\
`-dQEMUVPB`\
`-XParm-none-eabi-`\
`-Fu/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/rtl`\
`-Fu/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/packages`\
`-Fl/home/pi/ultibo/core/fpc/lib/fpc/3.2.4/units/armv7-ultibo/lib`

### Compiling an Application

------------------------------------------------------------------------

Compiling an application from the command line is quite simple, you just need to remember some extra parameters because of the different
environment. To compile something like the Hello World example open a
terminal window, change to the folder where the application is located
and add the path to FPC 3.2.4 Ultibo edition like this:

`export PATH=/home/pi/ultibo/core/fpc/bin:$PATH`

Then compile the application using this command:

`fpc -B -Tultibo -Parm -CpARMV7A -WpRPI2B @/home/pi/ultibo/core/fpc/bin/rpi2.cfg -O2 HelloWorld.lpr`

This example is for a Raspberry Pi 2B but can easily be adjusted for any other model by changing the appropriate parameters, so to compile for Raspberry Pi B instead try this:

`fpc -B -Tultibo -Parm -CpARMV6 -WpRPIB @/home/pi/ultibo/core/fpc/bin/rpi.cfg -O2 HelloWorld.lpr`

Or for a Raspberry Pi 3B use this one:

`fpc -B -Tultibo -Parm -CpARMV7A -WpRPI3B @/home/pi/ultibo/core/fpc/bin/rpi3.cfg -O2 HelloWorld.lpr`

And for a Raspberry Pi 4B use this one:

`fpc -B -Tultibo -Parm -CpARMV7A -WpRPI4B @/home/pi/ultibo/core/fpc/bin/rpi4.cfg -O2 HelloWorld.lpr`

And finally for the QEMU target the command line looks like this:

`fpc -B -Tultibo -Parm -CpARMV7A -WpQEMUVPB @/home/pi/ultibo/core/fpc/bin/qemuvpb.cfg -O2 HelloWorld.lpr`
