=The cobcurses-config Command=
Like many open sourced projects, CobCurses supports the cobcurses-config command to provide information about the installed version that you have. The command is self documenting with the use of the -h option, as shown below:
<pre>
$ cobcurses-config -h
Usage: cob-config [OPTIONS]
Options:
        [--prefix[=DIR]]
        [--exec-prefix[=DIR]]
        [--version]
        [--libs]
        [--cflags]
</pre>
==Option --prefix==
The --prefix option shows you the root directory where all of the CobCurses project components are installed. The following shows a typical example:
<pre>
$ cobcurses-config --prefix
/usr/local
</pre>
The command components would be installed beneath /usr/local (the prefix) in /usr/local/bin in this example. Other components, like the shared library would be installed in /usr/local/lib in this example. Your copy books and C header files would be located in the subdirectory /usr/local/include/cobcurses.
==Option --exec-prefix==
At this point in time, the "exec prefix" is identical to the prefix for CobCurses.
==Option --version==
This option can be used to query what version of CobCurses you have installed:
<pre>
$ cobcurses-config --version
0.92
</pre>
==Option --libs==
For the current version of CobCurses, this may only indicate the name of the curses(3X) library that it was built with. For example:
<pre>
$ cobcurses-config --libs
-L/usr/local/lib -lncurses
</pre>
Even though in this particular installation, the CobCurses shared library is also located in /usr/local/lib, this relationship may not always hold on other platforms. For the CobCurses shared library, use the results from --prefix and add "/lib" instead.

The --libs result provides information about other libraries that were necessary to build CobCurses programs. Given the way that Open-Cobol's modules work, you should not need to specify a curses library when linking your COBOL programs. Open-Cobol's own runtime libraries automatically load the curses(3X) library upon startup. CobCurses programs then only need to have access to its shared library via the [[Environment_Variables|COB_LIBRARY_PATH]] variable.
==Option --cflags==
The --cflags options returns information that is important to COBOL or C program compiles. These are compile options that help the compiler locate COPY books, or C header files. A typical example is shown below:
<pre>
$ cobcurses-config --cflags
-I/usr/local/include/cobcurses
</pre>