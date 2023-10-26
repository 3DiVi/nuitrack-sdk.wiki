### Orbbec Sensors

If your sensor is plugged in but is not detected by Nuitrack and is not active in Windows Device Manager, please install Orbbec Camera Driver for Windows. You can download this package on the official site [Orbbec](https://orbbec3d.com/develop/).

### Orbbec Astra Pro 

* If RGB stream shows a picture from your webcam or doesn't work at all on Windows then open `nuitrack.config` and set the value of `AstraProPerseeDepthProvider.CameraID` (usually it’s `0`, but if it doesn’t work, try `1`, `2`, and so on).
* If your're observing flipped RGB stream compared to the depth, please change `flip` field to the opposite for the corresponding sensor serial number inside `rgbSettings.config` file which is located in `$NUITRACK_HOME/data/` folder on Linux systems and `%NUITRACK_HOME%\data\` folder on Windows systems  

### Kinect V1

To install the driver for Kinect V1, download [Kinect SDK v1.8](https://www.microsoft.com/en-us/download/details.aspx?id=40278) and follow the [Install Instructions](https://www.microsoft.com/en-us/download/confirmation.aspx?id=40278).

_**Note**: If you use Windows 10, we recommend to run *KinectSDK-v1.8-Setup.exe* in compatibility mode for Windows 8._

### Kinect V2

Starting from v0.24.0-v0.36.11, Nuitrack supports Kinect V2 on Windows (64-bit) and Linux x64. To install the driver for Kinect V2, download [Kinect SDK v2.0](https://www.microsoft.com/en-us/download/details.aspx?id=44561) and follow the [Install Instructions](https://www.microsoft.com/en-us/download/confirmation.aspx?id=44561).

_**Warning**: Kinect SDK v2.0 does not support 32-bit version of Windows._

### Intel® RealSense™ Depth Camera D400 series

#### Windows/Linux 

* Supported OS versions: Windows 7, Windows 8.1, Windows 10 and Ubuntu 14.04 or higher
* Before using the sensor, you need to download and install Intel® RealSense™ SDK 2.0 [for Windows](https://goo.gl/hkhUdR) or [for Linux](https://goo.gl/wmFSuG)
* Supported camera firmware version: 5.12.7.100 or higher. To update the camera firmware, please, download the latest firmware from [the official Intel website](https://dev.intelrealsense.com/docs/firmware-releases)

#### Android

Support for RealSense on Android was added in Nuitrack v0.26.0.

* Recommended RealSense D415/D435 firmware version is 5.11.1.0
* Rooted and non-rooted devices can be used
* Read permission for a root folder is required. You can check the permissions using any file manager, for example, ES File Manager: if the "/" folder is empty, then read permissions for the root folder aren't granted in the current firmware version of your Android device.
* USB-OTG support is required
* RealSense D415 and D435 were tested with the following Android devices:
  * Odroid XU3 (Android 4.4.4 Kitkat) (rooted)
  * Samsung Galaxy S4 (Android 5 Lollipop) (non-rooted)
  * Samsung Galaxy S5 (Android 6 Marshmallow) (non-rooted)
  * Samsung Galaxy S6 (Android 7 Nougat) (non-rooted)
  * Samsung Galaxy S8/S8+ (Android 8 Oreo) (non-rooted)