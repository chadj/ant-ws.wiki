The device driver for your ANT+ usb stick needs to be updated to be compatible with the Node [usb](https://github.com/tessel/node-usb) and [ant-plus](https://github.com/Loghorn/ant-plus) modules.  This updated driver is partially backwards compatible and will break some functionality in existing applications such as [Zwift](https://zwift.com/) (calibrating ANT+ FE-C devices becomes unavailable for example).

## Install
1. Download and run [Zadig](http://zadig.akeo.ie/)
1. With Zadig open select Options -> List All Devices
1. In the device drop down select your ANT+ usb stick device
1. Toggle the driver selector to "libusb-win32".  Selecting "libusb-win32" is very important to retain partial compatibility with other applications. ![zadig1](https://s3-us-west-2.amazonaws.com/chadj-public/zadig1.png?new=true)
1. Click either the "Replace Driver", "Downgrade Driver" or "Reinstall Driver" button to complete the installation.

## Uninstall
To reinstall the original ANT+ usb drivers and restore full functionality in other software follow these steps:
1. Open the Device Manager
1. Expand the "libusb-win32 devices" option.                              
![zadig2](https://s3-us-west-2.amazonaws.com/chadj-public/zadig2.png)
1. Right click on your ANT+ usb device and select "Uninstall Device"
1. On the following dialog box click "Delete the driver software for this device"                              
![zadig3](https://s3-us-west-2.amazonaws.com/chadj-public/zadig3.png)
1. Click "Uninstall" to complete the process