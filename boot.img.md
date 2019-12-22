The boot.img is the linux kernel and start up RAM disk read by [[aboot]].  It has
* The linux kernel to run
* The command line to pass to the linux kernel
* A RAM disk, that contains the initial startup scripts

A boot.img can be extracted and examined using
http://newandroidbook.com/tools/imgtool.html

boot.img is signed, and this is checked by [[aboot]].  Changing the boot.img will cause [[aboot]] to not to load the boot.img.  The exception is if [[aboot]] is unlocked.

There are three kinds of boot.img's seen to date:
1. In production release software and the "dev" (pre-release test?) software the 'init' scripts performs a 'dm-verity create table' to check the signature of the root filesystem.  It only does this if a 'dm=' command line option is specified, and a 'dm=' command line option is included in all of these boot.imgs.  The 'init' script checks for a 'anki.dev=' command line option if the 'dm=' was not included.  If neither is include, the 'init' script will halt the boot up.
2. The factory recovery boot.img on each production Vector.  This boot.img has an empty RAM disk.  dm-verity in is enabled in its kernel, so it checks "RECOVERYFS" partition that is loaded as the root filesystem.
3. A 'true' developer OTA was found.  It has the same (or nearly so) init script as #1.   It does not include a "dm=" command line option.  It still needs the 'anki.dev=' command line option in order to boot.

A note 'anki.dev=' command line option.
This is created by special [[aboot]] -- not the one on production vectors.  This special [[aboot]] will add it to the command line only if the processor's chip serial number matches a serial number built into the [[aboot]] binary.  This number appears to be specified as part of the build process.