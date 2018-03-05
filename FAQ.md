# Hamlib Frequently Asked Questions
Here are some of the most common questions compiled from the hamlib mailing list and the hamlib documentation. 

## What is Hamlib?

Hamlib is fundamentally a C language linkable subroutine library, developed primarily using GNU tools on Linux systems. The library aims to provide a "rig-independent" application programming interface (API) that allows programmers to write applications that control transceivers, rotators, and other devices used in Amateur Radio and similar services. (These devices, except for rotators, are called "rigs".)

Hamlib provides bindings for languages other than C, such as C++, Lua, Python (2 and 3), Perl, and TCL. (some limitations may exist) There is an application program, rigctl, which may be used to control a rig from the command line or fron a script. A network daemon version rigctld is also in development and in use by various applications. 

## Who is the target user of Hamlib?

Hamlib is written to support programmers who are writing rig control, logging, and other applications related to Amateur Radio. General users (non-programmers) of Amateur Radio programs that use Hamlib for rig control may download and install the Hamlib library, but they should normally follow directions provided with their software application and look to the application provider for support. 

## I downloaded or purchased a program that uses Hamlib; where do I get support?

First, contact the application developer as they will be able to determine the source of the issue.  If it turns out to be a problem with Hamlib, you're invited to post your question to the [Hamlib Developer mailing list](https://sourceforge.net/projects/hamlib/lists/hamlib-developer).  Often this leads to a fix or enhancement for your particular device.  We do wish to encourage those users interested in testing their rigs to post to the list as we develop support in the associated backend(s).

## What platforms are supported?

The base platform is x86 Linux, but the source has been compiled in many architectures and should be portable to any platform supported by GNU GCC.

## Does Hamlib work under Windows?

Hamlib works under Windows, both 32 and 64 bit versions, as made available from the download section. It also works under the [Unix-like cygwin](http://www.cygwin.com/) environment for Windows. 

## Is my rig supported?

Check out the [supported radios] page. You could also type `rigctl --list` after having compiled and/or installed Hamlib. It will display a neat list sorted by Hamlib RigId including Manufacturer, Model number and backend Version number and status. Here is an example: 

~~~~
 Rig #  Mfg                    Model                   Version         Status
     1  Hamlib                 Dummy                   0.5             Beta
     2  Hamlib                 NET rigctl              0.3             Beta
   101  Yaesu                  FT-847                  0.5             Beta
   103  Yaesu                  FT-1000D                0.0.6           Alpha
   104  Yaesu                  MARK-V FT-1000MP        0.0.5           Alpha
   105  Yaesu                  FT-747GX                0.4.1           Beta
   106  Yaesu                  FT-757GX                0.4.1           Beta
   107  Yaesu                  FT-757GXII              0.4             Stable
   109  Yaesu                  FT-767GX                1.0             Stable
   110  Yaesu                  FT-736R                 0.3             Stable
   111  Yaesu                  FT-840                  0.1             Untested
~~~~

## How do I know if my rig really works with hamlib?

There is a fairly good description in the [README.betatester](https://github.com/Hamlib/Hamlib/blob/master/README.betatester) file, included with the Hamlib source code. The first tool to use would be `rigctl`, which is very powerful in testing basic rig commands. Suppose I own a Kenwood TS-850, which is hooked up to the first serial port in the Linux OS.

    $ rigctl -r /dev/ttyS0 -m 209

or on MS Windows:

    C:\> rigctl -r COM1 -m 209

Now type `f` to retrieve the rigs frequency or `m` to retrieve the mode. There is a full list of supported commands if you type `rigctl --help`. 

## It doesn't seem to work, what should I do?

You could try and start rigctl in verbose mode and see if you can see the rig output. Here is part of a trace from a Kenwood TS-870:

~~~~
$ rigctl -vvvvv -r /dev/ttyS0 -m 210

Rig command: f
TX 3 bytes
0000	 46 52 3b	FR;
RX 4 characters
0000	 46 52 30 3b	FR0;
TX 3 bytes
0000	 46 41 3b	FA;
RX 14 characters
0000	 46 41 30 30 30 31 38 31 31 30 30 30 30 3b	FA00018110000;
Frequency: 18110000
~~~~

If this fails, try to use a serial port terminal program like minicom and see if you can communicate with your rig with simple commands. You should set your rig to the highest baud-rate it can handle, which is the default for Hamlib or use the `-s` option with rigctl. 

## I have 2 programs which use Hamlib, can I use them with the same radio?

No, you can't. The serial port can only be accessed by one program at the same time. But Hamlib has a solution for this, it is called rigctld. This is a little networking program which accesses your radio and transmits information through a TCP protocol, so any program can use it. You need to run it with appropriate privileges to access serial port:

    $ rigctld -m 210 -r /dev/ttyS1 &

Next, you can start your favorite software and select NET rigctl or model 2 to access the information, or simply control it with the following:

    $ rigctl -m 2 -r localhost

For more information on the subject, see [Net_control].

**NB:** the program rpc.rigd and RPC backend (model 1901) are deprecated as of Hamlib 3.0.

## The serial port keeps on getting timeout, the rig works fine under DOS. What's wrong?

Here's an explanation from Wilbert Knol ZL2BSJ:

> The problem appears to bite the CAT interface powered from the RTS/CTS/DTR (+10V) and TXD (-10V) lines.
>
>If rigctl is run interactively, the circuit is powered up when the user comes to issue the first command, and all is OK. The rig responds as expected.
>
> However, when running the command from the shell prompt:
>
>    `$ rigctl -m 314 -r /dev/ttyUSB1 f`
>
> ...then the first rig query fails, because the electrolytics in the circuit are in the process of coming up to voltage. All subsequent rig queries work fine. So...there is nothing wrong with Hamlib. The hardware needs fixing!

Andrea Borgia IZ4FHT points out also that the previous problem can be fixed by using the `-C rts_state=ON` switch, which will force the RTS to power on the interface. The DTR signal can be set as well.

## What's the name of the 2nd serial port I have to pass under Windows?

    rigctl.exe -vvvvv -r com2 -m 117

## How come Hamlib can't access serial ports beyond COM9 under Windows?

You need to prefix the COM port name with `\\.\ `

    rigctl.exe -vvvvv -r \\.\com14 -m 117

This is in fact a [subtlety of Windows](http://support.microsoft.com/kb/115831). 

## I write applications. What do I need to do to link to Hamlib?

Hamlib uses [pkg-config](http://www.freedesktop.org/software/pkgconfig/). Find a package for your favorite distribution and OS, or build it from source. To build your Hamlib program, try

    $ gcc -o myprog `pkg-config --cflags --libs hamlib` myprog.c

This process can be integrated into your autoconf/automake build system with pkg.m4, included in the pkg-config package. Just add the line

    PKG_CHECK_MODULES(HAMLIB, hamlib, HAVE_HAMLIB=true, HAVE_HAMLIB=false)

to your `configure.ac`. In addition to `HAVE_HAMLIB`, the variables `HAMLIB_LIBS` and `HAMLIB_CFLAGS` will be created. To use them you'll have to `AC_SUBST` both of them separately. 

## `make install` is okay, but rigctl complains it cannot find a library. What's wrong?

Eric KA1EEC points out that after building Hamlib and installing with `make install`, you need to run `ldconfig` (as root) to regenerate the dynamic loader cache.

If you have no root priviledge on your system, you can do without it by appending the install library directory to your `LD_LIBRARY_PATH` environment variable. 

## The S-meter reading behaves strange. Do I have to live with it?

Be careful, that kind of minor flaw can make your life a hell. I advise you to have it fixed ;-) It's easy, it takes only 10 minutes or so.  Here's how to proceed:

1. Fire up the rigctl program released with the Hamlib package, and pass along options as needed (serial speed, etc.).
2. Tune to some frequency reporting S0 to the radio S-Meter.
3.  At rigctl prompt, issue "get_level" ('l' in short) of the level RAWSTR.
4.   Write down the S-level read on radio front panel, and the RAWSTR value retrieved.
5.   Repeat from step 2 with S9 and S9+60dB. Actually the more plots, the better, otherwise Hamlib does interpolation.
6.   Send the table to the [hamlib-developer mailing list](hamlib-developer@lists.sourceforge.net) and it will be added in the next release of Hamlib. 

**NB:** Be aware, the S-Meter of radios is far from being accurate. For owners with a fully equipped lab, you may want to make the up-mentioned measurements with a good Signal Generator and a set of calibrated attenuators. Greg W8WWV has an [insightful page about S-Meters](http://www.seed-solutions.com/gregordy/Amateur%20Radio/Experimentation/SMeterBlues.htm). 