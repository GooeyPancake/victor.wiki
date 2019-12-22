# aboot: The Android Boot loader
- The 'anki.dev' command line option

## decompiled aboot.c
The decompiled aboot (and others) can be found here
https://github.com/randym32/victor/tree/master/detail/decompiled

## `anki.dev=` command line option  (Developer ABOOT only)

The `aboot.c`in the OStarball source code has the following to code to trigger the inclusion of the `anki.dev=` command line flag:

```c
#ifdef QSN_LOCK
	ASSERT(board_chip_serial() == QSN_LOCK);
	is_anki_dev = true;
#endif
```

`board_chip_serial()` looks up the chip serial number from a structure in SMEM, (in `./bootable/bootloader/lk/platform/msm_shared/board.c`).  Typical chip serial numbers are in the IC silicon, and cannot be modified.  Since it is in SMEM there may be a chance that the serial number in the structure might be modifiable.  How is unknown. 

`QSN_LOCK` is compile flag set by the makefile `./bootable/bootloader/lk/makefile` if a `QSN_LOCK` was defined (on it's command line?).  This suggests that a developer aboot was made custom for each developer bot, or they shared the same serial numbers.

