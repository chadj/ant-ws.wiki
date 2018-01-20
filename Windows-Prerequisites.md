The device driver for your ANT+ usb stick needs to be updated to be compatible with the Node [usb](https://github.com/tessel/node-usb) and [ant-plus](https://github.com/Loghorn/ant-plus) modules.  This updated driver is backwards compatible and won't break compatibility with any existing applications such as [Zwift](https://zwift.com/).

## Instructions
1. Download and run [Zadig](http://zadig.akeo.ie/)
1. With Zadig open select Options -> List All Devices
1. In the device drop down select your ANT+ usb stick device
1. Toggle the driver selector to "libusb-win32".  Selecting "libusb-win32" is very important to retain compatibility with other applications. ![zadig1](https://s3-us-west-2.amazonaws.com/chadj-public/zadig1.png)
1. Click either the "Replace Driver" or "Downgrade Driver" button to complete the installation.  Don't worry about the word "Downgrade" this update is entirely necessary.