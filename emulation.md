# Emulating Vector's firmware and software

[[QEMU|https://www.qemu.org/]] based.

Status:
This requires a modified (non-Vector) kernel to launch.  At present the services do not launch: they exit with error code.  There is no emulation of the spine protocol or syscon (base-board firmware) features.


Files you need.  From Marcio Ota:
*  diskimage.img (all partition, and root password to root) https://mega.nz/#!ZMt0zawB!VbH-f1bKWgEHftvT1mvZEQ6QwN_w7WciQ2ChYMttpko
* apq8009-robot-boot.img-ramdisk.gz (original) https://mega.nz/#!hR9SFCSB!Bo9f7fQ9WNnL1z7NBNDz4FZgbC9_WLOzB-hM2WzbrC4
* vmlinuz-3.18.66-vexpress (compiled) https://mega.nz/#!dJdBRATT!p7GHjDT_lV2_SAaAjRHHVQ67oiBr9KcgkEzL7HSwTEo
* vexpress-v2p-ca9.dtb (compiled, optional) https://mega.nz/#!xVMlnAIT!1Mt3fGao4PvXJAZk7vViX8a3Qc7QDTJdxkT4CbAtnTg

you can use apq8009-robot-sysfs.img directly (-append " ... root=/dev/mmcblk0")