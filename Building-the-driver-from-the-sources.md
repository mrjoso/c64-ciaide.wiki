### If you decide to build the driver yourself, here are some tips:
GitHub shell

_clone the git repository, set PATH to your acme compiler_

$ PATH=$PATH:/d/win32bin/acme0.93

_enter the repository_

$ cd /d/data/github/c64-ciaide/geos

$ make

$ cd compiled

### Converting to GEOS format

DirMaster v3 - do not use!

Disk->More->Mark Disk for GEOS

**The resulting files are corrupted - unusable!**

According the YTM a lemon64 C1541 2.2 a 2.4 is buggy.
In 2.2, it writes a garbage file along with the file, and the 2.4 version just writes the buggy file.

### StarCommander
Using the StarCommander is the verified and safe option

DosBOX

Z:\>mount d d:\\

Z:>d:

D:>cd \win32bin\starco~1.83

scmain.exe

Unmount:

mount -u d

Make disk image -> Create GEOS disk

F5

copy into the GEOS disk and back - identical files with difference of 29 bytes, which are mentioned in source code.
