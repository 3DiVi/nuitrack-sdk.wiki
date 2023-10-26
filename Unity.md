## Unity 

### If you are using our NuitrackSDK.unitypackage and there are any problems
Run the `AllModulesScene` scene and follow the on-screen instructions. Also read the [Readme](https://github.com/3DiVi/nuitrack-sdk/tree/master/Unity3D) for more details

### If you run your project with Nuitrack in Unity with *Nuitrack AI Object Detection* enabled and after that the editor crashes:
* Close the Unity editor
* Replace the TBB library in your Unity editor with the library from Nuitrack:
  * *Windows*: copy the `cudnn64_7.dll` library from `NVIDIA GPU Computing Toolkit/CUDA/v9.0/bin` to your Unity editor folder (for example, `C:\Program Files\Unity\Hub\Editor\2019.4.8f1\Editor`)
* Run the Unity editor again