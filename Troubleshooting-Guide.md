### General recommendations
* Make sure that the date and time settings on your device are correct
* To get started with a new device, you must first install the drivers for it. Contact the device vendor to get the drivers
* After the first installation is complete, reboot the system to let the system changes take effect

## Windows

### If installation freeze on 66%

1. Run `clear_sys_env.bat` as Administrator;
2. Run `maintenance_tool.exe`
3. Install Nuitrack.

### Nuitrack freezes at 33% when uninstalling

1. Run `clear_sys_env.bat` as Administrator
2. Delete the Nuitrack folder manually 
3. Restarted the PC

### libnuitrack.dll not found

1. Check the `NUITRACK_HOME` and `Path` environment variables to see if the paths are correct.   
   Settings→System→Advanced system settings→Environment Variables…  
   <details><summary>Click to expand</summary>

   ![image](https://github.com/3DiVi/nuitrack-sdk/assets/58485580/afd74310-ccb5-440e-bef9-5d19b536a1e3)

   </details>

   Default paths: `NUITRACK_HOME=C:\Program Files\Nuitrack\nuitrack\nuitrack` and `Path=C:\Program Files\Nuitrack\nuitrack\nuitrack\bin`

2. Reboot your PC for the environment variables were applied.

### Error during installation process (com.3divi.nuitrack):
Execution failed (Unexpected exit code: 87):

1. Skip the error.
2. Wait for the installation is finished and run the following command from Windows PowerShell as Administrator:
`cmd /C icacls "C:\\Program Files\\Nuitrack\\nuitrack\\nuitrack\\data" /grant %USERNAME%:F /T`
    1. If your windows account/username have two words, please create a new account with just one

### I get an error “Handle not Valid” during activation

During installation, Nuitrack grants write permissions to the directory `NUITRACK_HOME*\*data` (the directory where the license is stored) for the current user. If you need to activate via another user in the future, you need to give write permissions for this directory yourself:
`icacls C:\Program Files\Nuitrack\nuitrack\nuitrack\data /grant <your_user_name>:F /T`

### Cannot found "nuitrack_InitializeFromConfig_E" entry point in DLL“libnuitrack”

Please check the environment variables:

- There should be the `NUITRACK_HOME` variable with the value of `<install-folder>\nuitrack`.
- The `PATH` variable should include the path to `<install-folder>\nuitrack\bin`.

### Cannot load library module or “The ordinal 900 could not be located …”

- For Nuitrack 0.36.13 and older, install [VC++ redistributable](https://github.com/3DiVi/nuitrack-sdk/blob/v0.36.13/doc/Install.md#software-requirements)

### Code execution error VCRUNTIME140.dll/MSVCP140.dll was not found

- For Nuitrack 0.36.13 and older, install [VC++ redistributable](https://github.com/3DiVi/nuitrack-sdk/blob/v0.36.13/doc/Install.md#software-requirements)

### During installation, some buttons are hidden

If you are using display scaling ≥125%, please set the display scaling to 100% during installation.

### Double-click on the nuitrack-windows-x64.exe nothing happens

Try to turn off the antivirus on your PC during the installation. Sometimes Nuitrack cannot be installed because of a false alarm from the antivirus.

### Error during activation `CURL (35)`, `SSL handshake`

If you get `CURL(35)` and `SSL handshake` errors, use the manual license activation link: https://cognitive.3divi.com/nuitrack/manual_activation/

### If the OpenNI 1.5 API doesn't work, register the Nuitrack dynamic module for OpenNI 1.5

* 32-bit: `"C:\Program Files (x86)\OpenNI\Bin\niReg.exe" -r <install-folder>\nuitrack\bin\libnuitrack_ni.dll <install-folder>\nuitrack\data`
* 64-bit: `"C:\Program Files\OpenNI\Bin64\niReg64.exe" -r <install-folder>\nuitrack\bin\libnuitrack_ni.dll <install-folder>\nuitrack\data`

### If you have any problems with your sensor, make sure that you allowed apps to access your camera

Select Settings → Privacy → Camera and turn on "Allow apps to access your camera"


***

## Linux

### If you see "ERROR: Couldn't open device ..." message when trying to use Nuitrack, try to set permissions for USB devices with the following command
  ```
  sudo chmod -R 777 /dev/bus/usb/
  ```

### If you installed the .deb package and encounter the following error:
  ```
  WARNING: Can not load library module: /usr/etc/nuitrack/middleware/libNuitrackModule.so
  ERROR: Empty factory for DepthProvider
  ```
  it can indicate that the *libcurl4-openssl-dev* package is not installed to your system. Run the following command to check the presence of this package:
  ```
  ldd /usr/etc/nuitrack/middleware/libNuitrackModule.so | grep curl
  ```
  If you see the output `libcurl.so => not found`, install the package by executing the command:
  ```
  sudo apt-get install libcurl4-openssl-dev
  ```

### If you have any errors with the Nuitrack libraries, make sure the environment variables **NUITRACK_HOME** and **LD_LIBRARY_PATH** are set correctly using the following commands:  
  ```
  echo $NUITRACK_HOME
  echo $LD_LIBRARY_PATH
  ```
  NUITRACK_HOME should be equal to `/usr/etc/nuitrack`. LD_LIBRARY_PATH should include `/usr/local/lib/nuitrack` path.  
  If the environment variables are empty, set them manually using the following commands (as root):
  ```
  echo "export NUITRACK_HOME=/usr/etc/nuitrack" > /etc/profile.d/nuitrack_env.sh
  echo "export LD_LIBRARY_PATH=/usr/local/lib/nuitrack" >> /etc/profile.d/nuitrack_env.sh
  . /etc/profile.d/nuitrack_env.sh
  ```

## Unity 

### If you are using our NuitrackSDK.unitypackage and there are any problems
Run the `AllModulesScene` scene and follow the on-screen instructions. Also read the [Readme](https://github.com/3DiVi/nuitrack-sdk/tree/master/Unity3D) for more details

### If you run your project with Nuitrack in Unity with *Nuitrack AI Object Detection* enabled and after that the editor crashes:
* Close the Unity editor
* Replace the TBB library in your Unity editor with the library from Nuitrack:
  * *Windows*: copy the `cudnn64_7.dll` library from `NVIDIA GPU Computing Toolkit/CUDA/v9.0/bin` to your Unity editor folder (for example, `C:\Program Files\Unity\Hub\Editor\2019.4.8f1\Editor`)
* Run the Unity editor again