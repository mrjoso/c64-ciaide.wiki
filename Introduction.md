This is original GEOS 2.0 driver for IDE64 created by YTM, fixed for IDE64 V4.x.

GEOS driver uses whole disk. Primary (master) IDE 0 or IDE 2.
It depends which drive is in Setup marked as the "System drive". Be careful, there is a possibility of unintentional substitution and formatting of the second drive... (it happened to me... :)

The whole solution is build on the tool hddtool 64, which formats the drive and at the same time it loads the IDE64 driver into the GEOS kernel. In needs to be placed on the GEOS boot disk after the CONFIGURE program.

To boot the GEOS, you need bootable GEOS floppy disk. It is recommended to put the DeskTop to the GEOS formated IDE64 drive than.



