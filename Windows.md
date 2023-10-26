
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