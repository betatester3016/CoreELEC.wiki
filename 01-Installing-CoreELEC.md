## How to install CoreELEC onto an Amlogic device.

Team CoreELEC strongly recommends running from SD card or USB flash drive! 

## Device specific notes

These instructions are for unsupported [**Amlogic soc S905X(n)**](https://coreelec.org/dtb/) based devices which have been reported to work with CoreELEC. End user support for these devices is provided by the [**CoreELEC User Support Forums**](https://discourse.coreelec.org/).

For officially supported devices please go [here](https://google.ca).

## Preparation

Use the [CoreELEC Download Helper](https://coreelec.org/#download) to obtain the desired CoreELEC Edition (Stable, Nightly or Legacy), and one of the following tools to create a bootable USB flash drive or (μ)SD card:

| Application | Linux | Mac | Windows |
|:----|:----:|:----:|:----:| 
| [LibreELEC USB-SD Creator](https://libreelec.tv/2016/08/usb-sd-creator/) | X | X | X |
| [UNetbootin](https://unetbootin.github.io/) | X | X | X |
| [USBImager](https://gitlab.com/bztsrc/usbimager/-/tree/master) | X | X | X |
| [Rufus](https://rufus.ie) | | | X |

## Creating a bootable media

Prepare a [Class 10](https://www.sdcard.org/developers/sd-standard-overview/speed-class/) (USH 1/V 10) or better (μ)SD card, or a USB flash drive as follows:


[ insert screenshots ]

NOTE: On some devices, only 1 USB port allows booting the device, try all USB slots to see which one works<p />
NOTE: Some devices are unable to boot from a USB drive.


Use your preferred image writing software to burn the downloaded image file to the (μ)SD card / USB flash drive.


When completed, the (μ)SD card / USB Flash Drive capacity should show as 512MB. The remainder of the drive will be initialized during first boot as storage partition for CoreELEC user data.

## Device trees

Browse to the Device Trees folder on the disk, and copy the correct .dtb 1.5k image file for your device to the root folder of the SD card / USB flash drive, then rename it to dtb.img.

      example: for a box with 2GB of RAM and 100Mbit Ethernet, you should download gxbb_p200_2G_100M.dtb
      example: for boxes with Gigabit Ethernet download gxbb_p200_1Gbit.dtb


Copy the [device tree](https://coreelec.org/dtb/) for the device to the main folder of SD card/USB drive and rename it to dtb.img.


## Booting the system

To boot the system for the first time use one from the following techniques:

NOTE: on some devices only one way of doing this works!

* Khadas VIM: insert the media and boot into [Upgrade Mode](https://docs.khadas.com/vim3/HowtoBootIntoUpgradeMode.html), CoreELEC will start automatically.
* MINIX U1 / U9: insert the media, plug in the power cord, then hold power button for a minimum of 6 seconds or until the CoreELEC logo appears.
* Terminal Emulator: boot to Android, insert boot media, install [Jackpal's Terminal Emulator for Android](https://github.com/jackpal/Android-Terminal-Emulator). Open a terminal and type `reboot update`, followed by a tap on the [Enter] key. The box should reboot to CoreELEC.
* Reset button: disconnect the power supply, insert boot media, push the reset button (sometimes only accessible with a toothpick via the AV port) and connect the power while holding the button. Wait until the CoreELEC logo appears, then release the button.

* menu button method (works with very few devices): disconnect the power supply, insert card/drive, push menu button on your remote control and connect the power while holding the button. Wait until LibreELEC logo appears and release the button.

* recovery method: boot into Android, insert card/thumb drive and choose Reboot to recovery. Your box should boot into LibreELEC.
* recovery method (2nd variant): if you have "Update" app pre-installed open it, insert SD card with LE/connect USB drive, and choose any ZIP file in the app for update. Your box should reboot to LE.
* recovery method (3rd variant): enable ADB (Google it) and issue adb reboot update command

## What's next?

[Setup Kodi](https://kodi.wiki/view/Settings) <p />
Setup CoreELEC (under construction)


