Instruction to build a micro:bit kl26z interface hex with an included bootloader that will update the bootloader partition on the next interface boot.

In essence follow the instructions from [GitHub/ARMmbed/DAPLink/docs/BOOTLOADER_UPDATES.md](https://github.com/ARMmbed/DAPLink/blob/master/docs/BOOTLOADER_UPDATES.md) (if the file in master is ever moved this is the latest snapshot at the time of writing: [BOOTLOADER_UPDATES.md@8e0e17cc62](https://github.com/ARMmbed/DAPLink/blob/8e0e17cc62f21253f281bd955a4f318fc83d194d/docs/BOOTLOADER_UPDATES.md)).

Things to take in consideration:
* Once you've added the `DAPLINK_BOOTLOADER_UPDATE` define (the top of `\source\daplink\interface\bootloader_update.c` is as good place as any), you have to build using the .\tools\build_release_uvision.bat script. Can't just build using the Keil IDE GUI.
* DAPLink issue opened to investigate [https://github.com/ARMmbed/DAPLink/issues/403](https://github.com/ARMmbed/DAPLink/issues/403)


Latest test image (0246): [kl26z_microbit_if_0246_with_bootloader.hex.zip attached to github.com/ARMmbed/DAPLink/issues/403](https://github.com/ARMmbed/DAPLink/files/1768501/kl26z_microbit_if_0246_with_bootloader.hex.zip)