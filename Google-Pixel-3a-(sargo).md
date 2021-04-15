**THIS PAGE IS UNDER CONSTRUCTION**

## Preparations

Download the rootfs for arm64 and the google-sargo adaptation package from the releases of this repository. You can also download devtools for arm64 if you so wish. Devtools may come handy if something goes wrong during installation. Also, it is recommended to ensure that you have the latest fastboot and adb versions. You will also need to have a recovery image (TWRP is recommended) for your phone.

After this, reboot your phone to fastboot (by pressing power and volume down buttons at the same time for a while) and connect the phone to your computer. Then, run following commands on your computer:

* `fastboot format:ext4 userdata`
* `fastboot boot /path/to/recovery.img`