## How to install CoreELEC onto an Amlogic device.

![toothpick](https://user-images.githubusercontent.com/49594656/122660724-04e70980-d149-11eb-8330-dd746c59554c.png)

#### Team CoreELEC strongly recommends running from (μ)SD Card / USB Flash Drive!

## Device specific notes

The instructions bellow are for [**ARM based SBC's and TV Boxes**](https://coreelec.org/dtb/) reported to work with CoreELEC. End user support for these devices is provided by the [**CoreELEC User Support Forums**](https://discourse.coreelec.org/).

## Preparation

**Requirements**:

* Personal Computer with Internet Access
* [Class 10](https://www.sdcard.org/developers/sd-standard-overview/speed-class/) (USH 1/V 10) or better (μ)SD Card or USB Flash Drive meeting device specifications ([1](https://github.com/betatester3016/CoreELEC/wiki/01-Installing-CoreELEC/#references))
* Image Writing Software
* Toothpick or paperclip (needed on some models to press the reset button)

**Image writing software**:

| Application | Function | Linux | Mac | Windows |
|:----|:----:|:----:|:----:|:----:| 
| [LibreELEC USB-SD Creator](https://libreelec.tv/2016/08/usb-sd-creator/) | Bootable Media Creator | X | X | X |
| [UNetbootin](https://unetbootin.github.io/) | Bootable Media Creator | X | X | X |
| [USBImager](https://gitlab.com/bztsrc/usbimager/-/tree/master) | Bootable Media Creator | X | X | X |
| [Rufus](https://rufus.ie) | Bootable Media Creator | | | X |

**Linux command line**: 

     gunzip ce_image.img.gz | dd of=</dev/path/to/bootmedia> bs=1M conv=fsync

## Creating boot media

Use the [CoreELEC Download Helper](https://coreelec.org/#download) to download the desired CoreELEC Edition (Stable, Nightly or Legacy) onto a personal computer, then use the **image writing software** to **create a bootable (μ)SD Card / USB Flash Drive** (boot media):

![image](https://user-images.githubusercontent.com/49594656/122330410-c0fdc580-cef8-11eb-9798-3689ca9487ea.png)

Once completed, the (μ)SD Card / USB Flash Drive capacity should show 512MB. **The remainder of the drive** will be initialized during first boot as storage partition for CoreELEC user data.

## Device tree

Browse to the [**device_trees**](https://coreelec.org/dtb/) folder on the boot media, and copy the **.dtb image file** for the device that will be running CoreELEC onto the main (root) folder of the (μ)SD Card / USB Flash Drive, then **rename it** to **dtb.img**

**NOTE**: this step might require removing and reinserting the boot media to have the partition recognized by the OS.

![image](https://user-images.githubusercontent.com/49594656/122331599-b7755d00-cefa-11eb-8225-6b0e532ae04f.png)

**Instructions**

Please use the tables bellow to identify a device tree for the target device:

Table 1 - Differences between a **generic** and a **device specific** device tree

| Type |  | Device | SoC | RAM | Device Tree |
|:-----|:-----|:-----|:-----|:-----|:-----|
| Generic dtb |  |~~TICTID TX6 Plus~~ | **`S905X3`** | **`4G`**  | sm1_s905x3_4g_**`1gbit`** | 
| Device specific dtb|  | **`Odroid C4`** | ~~S905X3~~ | ~~4G~~ | **sm1_s905x3_`odroid_c4`** |

Table 2 - Board reference & SoC status within CoreELEC development cycle

**Legend**

| Latest (Matrix) | _Legacy_ (9.2.7) | ~~Retired~~ (sorry) |
|:-----:|:-----:|:-----:|

| BOARD | SoC |
|:-----|:-----|
| ~~AXG~~ | ~~A113X~~, ~~A113D~~ |
| G12A | S905X2, ~~S905D2~~ |
| G12B | S922X, A311D |
| GXBB | _S905_, _S905H_, _S905M_ |
| GXL | S905D, S905X, S905W, S905L, S905M2, S805X, S805Y |
| GXM | _S912_ |
| SM1 | S905X3, S905D3 |
| ~~TXLX~~ | ~~962X~~, ~~962E~~ |

## Booting CoreELEC

To boot CoreELEC for the first time, one the following techniques can be used:

**TV box**

* **Android APK method**: [Reboot to LibreELEC](https://play.google.com/store/apps/details?id=me.thomastv.rebootupdate) reportedly works with CoreELEC. Insert boot media and run the app, then follow the onscreen instructions. The device should reboot into CoreELEC.
* **Terminal Emulator method**: boot to Android, insert boot media, install [Jackpal's Terminal Emulator for Android](https://github.com/jackpal/Android-Terminal-Emulator). Open a terminal and type `reboot update`, followed by the [Enter] key. The device should reboot into CoreELEC.
* **Reset Button method**: also called the "toothpick method". Disconnect the power supply, insert boot media, push the reset button (sometimes only accessible with a toothpick or paperclip, can be hidden in the AV port), and connect the power while holding the button. Wait until the CoreELEC logo appears, then release the button.
* **Menu Button method**: this method has been reported to work with some devices. Disconnect the power supply, insert boot media, then push menu button of the remote control, and connect the power while holding the button. Wait until the CoreELEC logo appears, then release the button.
* **Recovery method #01**: boot into Android, insert boot media and choose `reboot to recovery`. The device should boot into CoreELEC.
* **Recovery method #02**: if the device has an "Update" app pre-installed, open it, insert boot media, and choose any ZIP file in the app for update. The device should now boot into CoreELEC.
* **Recovery method #03**: enable [ADB](https://support.honeywellaidc.com/s/article/How-to-use-adb-over-TCPIP-connect) and issue `adb reboot update`, followed by [Enter].
* **Specific MINIX devices**: insert boot media, plug in the power cord, then hold power button for a minimum of 6 seconds or until the CoreELEC logo appears.

**SBC**

* **Khadas VIM**: insert boot media and start in [Upgrade Mode](https://docs.khadas.com/vim3/HowtoBootIntoUpgradeMode.html). The device should now boot into CoreELEC.
* **Odroid**: insert boot media, unplug eMMC, then power on. The device should now boot into CoreELEC.

**Notes**

* on certain devices only one method is possible. The methods are listed from easy to complex. Please try each method before seeking support.
* on some devices, only 1 USB slot allows for booting the device. Please try each USB slot before seeking support.
* some devices only boot from (μ)SD Card while others only accept a USB Flash Drive.

## Remote Control Unit

CoreELEC natively supports a vast selection of infrared remote control units (remote).

If CoreELEC does not respond as expected to an otherwise functional factory remote, a compatible [remote configuraton file](https://github.com/CoreELEC/remotes/tree/main/AmRemote) can be copied onto the main (root) folder of the boot media to make the remote work. 

## Vacuum Fluorescent Display (VFD)

![image](https://user-images.githubusercontent.com/49594656/123199478-8ce45080-d474-11eb-98d6-ae093b5727f1.png)

For devices with a VFD similar to the one in the picture above:

* Proceed to the [VFD Repository](https://github.com/arthur-liberman/vfd-configurations)
* Find a configuration that matches the device and rename it to vfd.conf
* Ensure the file is saved in **RAW** format
* Copy the vfd.conf file to the /storage/.config/ folder of the device
* Install the OpenVFD Service via the Kodi addon manager from the CoreELEC Repository
* Reboot the device

_Currently only 1 device is know to require a custom dtb.img: the A95X-R2. The dtb.img for this device can be found in the device_trees folder of the boot media._

## Next steps

[Setup Kodi](https://kodi.wiki/view/Settings) <p />
[Setup CoreELEC](https://github.com/betatester3016/CoreELEC/wiki/Configuration-Addon) **(under construction)**

## References

([1](https://github.com/betatester3016/CoreELEC/wiki/01-Installing-CoreELEC#preparation)) ensure boot media is compatible with device (eq: a device with a 16Gb (μ)SD Card slot might be unable to boot from a 32Gb (μ)SD Card). 8Gb should be recognized by the vast majority of Android TV Boxes.