# Prerequisites
Please note that this set of steps is not meant to replace the install instructions provided the manufacturer.
* Download and install the Astra driver from [orbbec3d.com](https://orbbec3d.com/develop/)
* Download the latest Astra SDK for Visual Studio from the same website
* After extracting the Astra SDK, you should be able to run the provided samples in the `bin` directory.

# Running the Orbbec Astra camera with MetriCam
* After building your project, copy the following files and folders from the AstraSDK's `bin` directory next to your compiled binary:
```
astra.dll
astra_core.dll
astra_core_api.dll
OpenNI.dll
OpenNI2.dll
OpenNI2/
Plugins/
```