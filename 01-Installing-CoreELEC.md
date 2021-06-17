## How to install CoreELEC onto an Amlogic device.

#### Team CoreELEC strongly recommends running from (μ)SD card / USB Flash Drive!

## Device specific notes

These instructions are for unsupported [**Amlogic soc S905X(n)**](https://coreelec.org/dtb/) based devices which have been reported to work with CoreELEC. End user support for these devices is provided by the [**CoreELEC User Support Forums**](https://discourse.coreelec.org/).

Officially supported devices are covered in a different [section](https://github.com/betatester3016/CoreELEC/wiki/01-Installing-CoreELEC/#supported-devices).

## Preparation

Use the [CoreELEC Download Helper](https://coreelec.org/#download) to obtain the desired CoreELEC Edition (Stable, Nightly or Legacy), and any of the following free to use tools, to create a bootable (μ)SD card / USB Flash Drive (boot media):

| Application | Linux | Mac | Windows |
|:----|:----:|:----:|:----:| 
| [LibreELEC USB-SD Creator](https://libreelec.tv/2016/08/usb-sd-creator/) | X | X | X |
| [UNetbootin](https://unetbootin.github.io/) | X | X | X |
| [USBImager](https://gitlab.com/bztsrc/usbimager/-/tree/master) | X | X | X |
| [Rufus](https://rufus.ie) | | | X |
| [7-Zip](https://www.7-zip.org/download.html ) | X | X | X |

## Creating a boot media

Extract the downloaded 

Prepare a [Class 10](https://www.sdcard.org/developers/sd-standard-overview/speed-class/) (USH 1/V 10) or better (μ)SD card or USB Flash Drive by using the image writing software to create a bootable CoreELEC media on (μ)SD card / USB Flash Drive.

![image](https://user-images.githubusercontent.com/49594656/122330410-c0fdc580-cef8-11eb-9798-3689ca9487ea.png)

Once completed, the (μ)SD card / USB Flash Drive capacity should show as 512MB. The remainder of the drive will be initialized during first boot as storage partition for CoreELEC user data.

## Device tree

Browse to the Device Trees folder from the boot media, and copy the .dtb image file for the device CoreELEC will be running on to the the main (root) folder of the (μ)SD card / USB Flash Drive, then rename it to dtb.img

      example: for a device with 2GB of RAM and 100Mbit Ethernet, select gxbb_p200_2G_100M.dtb
      example: for a device with Gigabit Ethernet select gxbb_p200_1Gbit.dtb

## Booting CoreELEC

To boot CoreELEC for the first time, one the following techniques can be used:

* **Android Package method**: [Reboot to LibreELEC](https://play.google.com/store/apps/details?id=me.thomastv.rebootupdate) reportedly works with CoreELEC. Insert boot media and run the app, then follow the onscreen instructions. The device should reboot into CoreELEC.
* **Terminal Emulator Method**: boot to Android, insert boot media, install [Jackpal's Terminal Emulator for Android](https://github.com/jackpal/Android-Terminal-Emulator). Open a terminal and type `reboot update`, followed by the [Enter] key. The device should reboot into CoreELEC.
* **Reset Button method**: also called the "toothpick method". Disconnect the power supply, insert boot media, push the reset button (sometimes only accessible with a toothpick or paperclip, can be hidden in the AV port), and connect the power while holding the button. Wait until the CoreELEC logo appears, then release the button.
* **Menu Button method**: this method has been reported to work with some devices. Disconnect the power supply, insert boot media, then push menu button of the remote control, and connect the power while holding the button. Wait until the CoreELEC logo appears, then release the button.
* **Recovery method #01**: boot into Android, insert boot media and choose `reboot to recovery`. The device should boot into CoreELEC.
* **Recovery method #02**: if the device has an "Update" app pre-installed, open it, insert boot media, and choose any ZIP file in the app for update. The device should now boot into CoreELEC.
* **Recovery method #03**: enable [ADB](https://support.honeywellaidc.com/s/article/How-to-use-adb-over-TCPIP-connect) and issue `adb reboot update`, followed by [Enter].

## Notes

* on certain devices only one method is possible, so please try each method before seeking support.
* on some devices, only 1 USB slot allows for booting the device. Try each USB slot to find a working one.
* some devices only boot from (μ)SD card while others prefer a USB Flash Drive.

## Supported Devices

Follow the instructions above but ignore the device tree section.

* Khadas VIM: insert the media and boot into [Upgrade Mode](https://docs.khadas.com/vim3/HowtoBootIntoUpgradeMode.html), CoreELEC will start automatically.
* MINIX U1 / U9: insert the media, plug in the power cord, then hold power button for a minimum of 6 seconds or until the CoreELEC logo appears.

## Next steps

[Setup Kodi](https://kodi.wiki/view/Settings) <p />
Setup CoreELEC (under construction)