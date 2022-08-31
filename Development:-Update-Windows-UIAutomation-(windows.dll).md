## Required tools to create a windows.dll to update UIAutomation API

In order to build the native code, a view of manual steps need to be executed;

1. In order to build the windows native code, Nmake and the compile for Microsoft visual studio are required.
These tools can be downloaded using the following [link](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=15#).
2. Install the Visual Studio tools on your machine (remember the path where the tools are installed)
3. Download [compile_w10.bat](https://github.com/florendg/testar_floren/releases/download/PERFORMANCE/compile_w10.bat) 
and [clean_w10.bat](https://github.com/florendg/testar_floren/releases/download/PERFORMANCE/clean_w10.bat)
4. Copy clean.bat and compile.bat to the folder windows/native_src within the TESTAR project
5. Adapt compile.bat and clean.bat. Set *PATH* to the installation folder used in step 2.
CALL "C:<*PATH*>\2017\BuildTools\Common7\Tools\VsDevCmd.bat" -arch=x64

**NOTE:** TESTAR requires Visual Redistributable which can be downloaded from the following
 [link]( https://go.microsoft.com/fwlink/?LinkId=746572 ). Also, a JAVA 1.8 JDK is required.

## Windows 7 and Windows Server 2012

Windows 7 & Windows Server 2012 use different Windows API calls compared with Windows 10, 11, Server 2016, and Server 2019.  

We have a branch that contains (`testar/resources/windows7`) and allows the compilation of this Windows 7 and Server 2012 DLL file.  
https://github.com/TESTARtool/TESTAR_dev/tree/master_windows7  
https://github.com/TESTARtool/TESTAR_dev/tree/master_windows7/testar/resources/windows7  

A distributed version of TESTAR v2.5.0 ready to work with Windows 7 and Windows Server 2012 can be downloaded here:  
https://github.com/TESTARtool/TESTAR_dev/releases/download/v2.5.0/testar_w7_2.5.0.zip

The open issues related to this TESTAR_w7 version can be found here:  
https://github.com/TESTARtool/TESTAR_dev/issues/264  