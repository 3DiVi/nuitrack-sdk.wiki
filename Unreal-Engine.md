### If you run your project with Nuitrack in Unreal Engine and encounter the following exception:  
```
NuitrackException (TerminateException): WARNING: Cannot load library module: C:\Program Files\Nuitrack\nuitrack\nuitrack/middleware/NuitrackModule.dll
ERROR: TBB version mismatch: runtime library version is 9102, but the application was compiled with the 11102 version!
```  
follow the steps below (refer to [the Intel® Threading Building Blocks documentation](https://www.threadingbuildingblocks.org/docs/help/reference/appendices/known_issues/interoperability.html) for more details):
* Close the Unreal Editor
* Replace the TBB library in your Unreal Editor with the library from Nuitrack:
  * *Windows*: copy the `tbb.dll` library from `%NUITRACK_HOME%/bin` to your Unreal Editor folder (for example, `C:\Program Files\Epic Games\UE_${VERSION}\Engine\Binaries\Win64`);
* Run the Unreal Editor again
