## Basic troubleshooting steps

CoreELEC has the ability to **boot from external media**, which makes this option ideal for troubleshooting.

Before reaching out to the [CoreELEC User Forums](https://discourse.coreelec.org/), **try first to reproduce the issue with a fresh installation on external media**.

If the issue is not solved by a clean install, please follow this guide to retrieve a debug log of the system:

* Enable debug logging in Kodi settings

![image](https://user-images.githubusercontent.com/49594656/122451760-2049ed00-cf6e-11eb-83b5-e752da146daa.png)

* reboot the device
* reproduce the issue
* proceed with the steps below:

Go to: Settings / CoreELEC / System

![logs](https://user-images.githubusercontent.com/49594656/122453578-24770a00-cf70-11eb-8e75-2e7a6a1da608.png)

A link to http://ix.io will be generated, containing the debug information of the device. Please post this link when asking for support.

## Other debug information

Sometimes other debug information is needed like for example dmesg output.

Create an SSH connection to the device and enter:

      dmesg | paste

A link will be created which can be used when requesting support.