The following is my current Cygwin fstab:
```
# /etc/fstab
#
#    This file is read once by the first process in a Cygwin process tree.
#    To pick up changes, restart all Cygwin processes.  For a description
#    see https://cygwin.com/cygwin-ug-net/using.html#mount-table

# The 1st mapping is required for Swan's XFCE shell. For some reason, it
#	seems to ignore the following, even upon a machine reboot:
# none 		/			cygdrive 	binary,user 			0 		0

# Win path	Mount point	type		options			5th Unused	6th Unused
none 		/cygdrive	cygdrive 	binary,user 			0 		0

# this allows me to eliminate the /cygdrive prefix
C:			/c			cygdrive	binary,user				0		0
D:			/d			cygdrive	binary,user				0		0
```
