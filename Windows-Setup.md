![Source Dynamo Code Automation Wiki](https://adaptableapps.net/images/Source_Dynamo_Logo_White_On_Black.svg)
## Setup Windows for development

### Getting started

Development of systems built with on Source Dynamo is supported on macOS, Linux and Windows 10/11 operating systems.

`Note:`
- See below for detailed compatibility, as not all platforms projects can be built on all operating systems due to restrictions in the build tools that are beyond our control
- Please ensure all files you create are encoded as `UTF-8` and `LF` line endings for cross platform compatibility.

## Setting up Windows for development

### Winget
  - Windows Package Manager - for easy installing and updating of Windows Applications
  - Install Winget:
    - https://learn.microsoft.com/en-us/windows/package-manager/winget/

### Microsoft Windows Terminal:
  - Modern terminal for Windows from Microsoft for much better experience running Powershell scripts
  - From the Windows Console app run the following:
```
winget install microsoft.windowsterminal
```

### Source Dynamo Installation:

  - Open Windows Terminal and make sure you are on a Powershell tab
  - Run the following commands to install Source Dynamo:
```powershell
winget install AdaptableApps.SourceDynamo
```

### Source Dynamo Configuration:
- 
- Open Windows Terminal as `Administrator` and make sure you are on a Powershell tab
- Run the following commands to configure Source Dynamo:
```powershell
sourcedynamo configure
```
  - Answer the questions it asks for your subscription information
  - Close the Administrator Windows Terminal
