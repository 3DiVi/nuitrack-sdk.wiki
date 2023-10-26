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
