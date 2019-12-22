# aboot: The Android Boot loader
- The decompiled aboot
- The aboot source in OStarball 
- The 'anki.dev' command line option
- Bugs in aboot

Background:
aboot is loaded by the secondary bootloader (SBL), which checks its signature.  aboot in turn loads [[boot.img]].
To allow modifications to [[boot.img]] without the signing key, we need a method to unlock / disable aboot signature checking.
(In turn, if we wished to modify aboot, we would need a method to unlock/disable SBL's checking of aboot.)

## decompiled aboot.c
The decompiled aboot (and others) can be found here
https://github.com/randym32/victor/tree/master/detail/decompiled

The decompile code matches key areas of the aboot.c in the OStarball.  This provides confidence that decompilation was on the right track, and confidence that the code OStarball matches.

## The aboot source in OStarball
- Key differences
- Compilation flags

### Key differences
- reading device fastboot/unlock flags
- fastboot

### reading device fastboot/unlock flags 
`aboot_init()` in aurora’s repository calls two procedures to read the unlock & fastboot flags:

```c
void aboot_init(const struct app_descriptor *app)
{
	…
	ASSERT((MEMBASE + MEMSIZE) > MEMBASE);

	read_device_info(&device);
	read_allow_oem_unlock(&device);
```

The OStarball.v160.tgz `aboot.c` removed those two reads; the linker removed the procedures so they can't be found in the decompiled `aboot.c`:

```c
void aboot_init(const struct app_descriptor *app)
{
	…
	ASSERT((MEMBASE + MEMSIZE) > MEMBASE);

	device.is_unlocked = false;
	device.is_tampered = false;
	device.is_unlock_critical = false;
	device.charger_screen_enabled = false;
	device.verity_mode = true;
```

The missing calls to `read_device_info()`, `read_allow_oem_unlock()`, and the added defaults for `device` matches the decompiled aboot.

### Other Possibilities to unlock aboot
Melanie_T has proposed that there may be a path to unlock aboot via RPMB (not to be confused with RPM); this requires an analysis of TZ, extraction of shared keys and unlocking a shared key that is used to encrypt information in RPMB.

### fastboot
From CyrilPeponent:
DISABLE_FASTBOOT_CMDS is set to 1 in their target build of USER_BUILD:
`opensource-1.6/poky/meta-qti-bsp/conf/distro/msm-user.conf` contains `USER_BUILD=1`

This disables all of the useful fastboot commands, including the "continue" that would load and launch a [[boot.img]] without signature checking it:

```c
#ifndef DISABLE_FASTBOOT_CMDS
                        /* Register the following commands only for non-user builds */
                        {"flash:", cmd_flash},
                        {"erase:", cmd_erase},
                        {"boot", cmd_boot},
                        {"continue", cmd_continue},
                        {"reboot", cmd_reboot},
                        {"reboot-bootloader", cmd_reboot_bootloader},
                        {"set_active",cmd_set_active},
#if UNITTEST_FW_SUPPORT
                        {"oem run-tests", cmd_oem_runtests},
#endif
#endif
```

the only fastboot stuff available is:
```c
fastboot_publish("max-download-size", (const char *) max_download_size);
fastboot_publish("charger-screen-enabled",
fastboot_publish("off-mode-charge", (const char *) charger_screen_enabled);
fastboot_publish("display-panel",
fastboot_publish("version-bootloader", (const char *) device.bootloader_version);
fastboot_publish("version-baseband", (const char *) device.radio_version);
fastboot_publish("secure", is_secure_boot_enable()? "yes":"no");
fastboot_publish("variant", (const char *) get_variant);
fastboot_publish("battery-voltage", (const char *) battery_voltage);
fastboot_publish("battery-soc-ok", (const char *) battery_soc_ok);
```

These match the strings and tables found in the decompiled aboot.c; no other fastboot commands were observed in the decompiled code.  Note: `is_secure_boot_enable()` is in `./bootable/bootloader/lk/platform/msm_shared/scm.c` It checks the boot fuses burned in the processor


#### Reason for reboot flag as a method to get into fastboot
{Status: this section doesn't let anyone bypass verification.. so it's a dead end}

aboot also checks reason reason for reboot to decide to go into fastboot:

```c
#if USE_PON_REBOOT_REG
	reboot_mode = check_hard_reboot_mode();
#else
	reboot_mode = check_reboot_mode();
#endif
	if (reboot_mode == RECOVERY_MODE)
	{
		boot_into_recovery = 1;
	}
	else if(reboot_mode == FASTBOOT_MODE)
	{
		boot_into_fastboot = true;
	}
	else if(reboot_mode == ALARM_BOOT)
	{
		boot_reason_alarm = true;
	}
```

The use of the hard reboot  is of the reboot module which was enabled:
```sh
#Enable the external reboot functions
ENABLE_REBOOT_MODULE := 1
#Use PON register for reboot reason
USE_PON_REBOOT_REG
```


The reason codes are   https://source.android.com/devices/bootloader/boot-reason
```c
enum reboot_mode {
REBOOT_COLD = 0,
REBOOT_WARM,
REBOOT_HARD,
REBOOT_SOFT,
REBOOT_GPIO,
};
```

The `check_hard_reboot_mode()` comes down to checking a register that persists across resets:
```c
#define PON_SOFT_RB_SPARE (0x88f)
unsigned check_hard_reboot_mode(void)
{
    uint8_t hard_restart_reason = 0;
    
    /* Read reboot reason and scrub it
     * Bit-2 to bit-7 of SOFT_RB_SPARE for hard reset reason
     */
    hard_restart_reason = REG_READ(PON_SOFT_RB_SPARE);
    REG_WRITE(PON_SOFT_RB_SPARE, hard_restart_reason & 0x03);
    
    /* Extract the bits 2 to 7 and return */
//    return (hard_restart_reason & 0xFC) >> 2;
    return (hard_restart_reason << 0x16) >> 0x18;
}
```

From ADB (and possibly a root the command line?), this can be set using the android property `sys.powerctl`

It might be possible to use EDL/QDL/Sahara protocol in the primary and secondary bootloader to issue a command to write 4 bytes to PON_SOFT_RB_SPARE... this would let aboot into fastboot mode (which is useless, per above)
https://alephsecurity.com/vulns/aleph-2017028  makes it seem like this would be

```xml
<poke address64="ADDR" SizeInBytes="4" value="2"/>
```

### Boot fuses
The following are the possible boot fuses, and their bit indices.  Their meaning (for now) can be inferred from their name:

```c
#define SECBOOT_FUSE_BIT                  0
#define SECBOOT_FUSE_SHK_BIT              1
#define SECBOOT_FUSE_DEBUG_DISABLED_BIT   2
#define SECBOOT_FUSE_ANTI_ROLLBACK_BIT    3
#define SECBOOT_FUSE_FEC_ENABLED_BIT      4
#define SECBOOT_FUSE_RPMB_ENABLED_BIT     5
#define SECBOOT_FUSE_DEBUG_RE_ENABLED_BIT 6
```




### Compilation flags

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

## Bugs in aboot
There appear to be bugs in Vector's stock aboot.  The following appears in Vector's boot logs (it's very repeatable):

```txt
 Kernel command line:  androidboot.bootdevice=7824900.sdhci androidboot.authorized_kernel=true androidboot.baseband=apqnoinitrd ro  […]
```

Notice the lack of space between the “apq” and “noinitrd”.  There should be a space.  The first is a command line option generated by aboot, the second is part of the command line string in [[boot.img]].
aboot doesn’t always add a space in, and can clobber an argument.  

This probably explains why the `noinitrd` is not honored and loads the RAM disk.
