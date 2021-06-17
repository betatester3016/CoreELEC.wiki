## Basic troubleshooting steps

Before reaching out to our support forum, first try to reproduce the error with a fresh installation on external meda.

If the issue is not solved by a clean instal, follow this guide to retrieve a debug log of the system:

* enable debug logging in Kodi settings

![image](https://user-images.githubusercontent.com/49594656/122451760-2049ed00-cf6e-11eb-83b5-e752da146daa.png)

* reboot the device
* reproduce the issue
* proceed to the steps below:

Go to: Settings / CoreELEC / System

![logs](https://user-images.githubusercontent.com/49594656/122452415-da415900-cf6e-11eb-9969-def33f1cd145.png)


A link to http://ix.io will be generated, containing the debug information of the device. Please post this link requesting support.

## Other debug information

Sometimes other debug information are needed like dmesg.

Open a SSH connection to your device and enter:

      dmesg | paste

A link will be created which can be useed when requesting support.