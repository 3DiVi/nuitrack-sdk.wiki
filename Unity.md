## Unity 

### If you are using our NuitrackSDK.unitypackage and there are any problems
Run the `AllModulesScene` scene and follow the on-screen instructions. Also read the [Readme](https://github.com/3DiVi/nuitrack-sdk/tree/master/Unity3D) for more details

### If you run your project with Nuitrack in Unity with *Nuitrack AI Object Detection* enabled and after that the editor crashes:
* Close the Unity editor
* Replace the TBB library in your Unity editor with the library from Nuitrack:
  * *Windows*: copy the `cudnn64_7.dll` library from `NVIDIA GPU Computing Toolkit/CUDA/v9.0/bin` to your Unity editor folder (for example, `C:\Program Files\Unity\Hub\Editor\2019.4.8f1\Editor`)
* Run the Unity editor again

### I cannot build my Unity project with Nuitrack!
Make sure that you installed Nuitrack correctly following our [Installation Instructions 161](https://github.com/3DiVi/nuitrack-sdk/blob/master/doc/Install.md).

Also make sure that you have installed the msi packages from the downloaded Nuitrack archive. You need these packages installed on your computer to resolve missing dependencies for the Nuitrack module.

Try to run Basic Unity Sample from Nuitrack unitypackage to check whether Nuitrack works fine or not: import NuitrackSDK.unitypackage to your Unity project and run “BasicSkelet” from the "Scenes" folder.

### I get “DllNotFoundException: libnuitrack” error!
Make sure that NUITRACK_HOME and PATH environment variables are set correctly and for all users. You have to restart Unity after setting these variables.
In Unity, select “Nuitrack SDK/Nuitrack/NuitrackAssembly/nuitrack.net.dll” and tick "Any Platform" in the “Inspector” tab.

### When I run Nuitrack samples, my console log is filled with errors stating that "The type or namespace name `nuitrack' could not be found. Are you missing an assembly reference?".

Please, try to select Nuitrack SDK/Nuitrack/NuitrackAssembly/nuitrack.net.dll (in Unity) and tick "Any Platform" in the “Inspector” tab. This issue may occur in case this value is unticked.

### I'm getting this error when starting the Unity demo scenes: Nuitrack native libraries initialization error: INIT_NUITRACK_NOT_SUPPORTED

This error occurs at start of a Unity project with Nuitrack, however, it does not indicate any particular error. So don’t worry, this is a regular case and everything should work fine.