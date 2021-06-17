## Basic troubleshooting steps

Before reaching out to our support forum, first try to reproduce the error with a fresh installation on external meda.

If the issue is not solved by a clean instal, follow this guide to retrieve a debug log of the system:

* enable debug logging in Kodi settings

![image](https://user-images.githubusercontent.com/49594656/122451760-2049ed00-cf6e-11eb-83b5-e752da146daa.png)

* reboot the device
* reproduce the issue
* proceed to the steps below:



Settings
CoreELEC
System
Upload latest ...



You will get a http://ix.io 74 URL with your debug information of the device.
Please post this URL when requesting support.

Other debug information:
Sometimes other debug information are needed like dmesg.

Open a SSH connection to your device and enter:

      dmesg | paste

You will receive a http://ix.io 75 URL as result what you can use to request support.