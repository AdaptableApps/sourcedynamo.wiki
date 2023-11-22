![Source Dynamo Code Automation Wiki](https://adaptableapps.net/images/Source_Dynamo_Logo_White_On_Black.svg)
## Setup Windows for development

### Getting started

Development of systems built with on Source Dynamo is supported on macOS, Linux and Windows 10/11 operating systems.

`Note:`
- See below for detailed compatibility, as not all platforms projects can be built on all operating systems due to restrictions in the build tools that are beyond our control
- Please ensure all files you create are encoded as `UTF-8` and `LF` line endings for cross platform compatibility.
- It is not supported to install Source Dynamo into WSL - rather follow the below instructions and run it from your Windows Terminal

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

### Powershell Version 7 or higher
- Latest Powershell Version for newer features required for commands further down below
- Install Winget:
  https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4

### Source Dynamo Installation:

  - Open Windows Terminal and make sure you are on a Powershell tab
  - Run the following commands to install Source Dynamo:

#### Intel/Amd x64 Processors

[//]: # (```powershell)
[//]: # (winget install AdaptableApps.SourceDynamo)
[//]: # (```)
```powershell
Invoke-WebRequest -Uri "https://releases.adaptableapps.net/sourcedynamo/latest/win-x64/sourcedynamo.win-x64.msi" -Outfile "$Env:TEMP\sourcedynamo.win-x64.msi" && Start-Process "$Env:TEMP\sourcedynamo.win-x64.msi" -ArgumentList $MSIArguments -passthru | wait-process
```

#### Intel/Amd x86 Processors

[//]: # (```powershell)
[//]: # (winget install AdaptableApps.SourceDynamo)
[//]: # (```)
```powershell
Invoke-WebRequest -Uri "https://releases.adaptableapps.net/sourcedynamo/latest/win-x86/sourcedynamo.win-x86.msi" -Outfile "$Env:TEMP\sourcedynamo.win-x86.msi" && Start-Process "$Env:TEMP\sourcedynamo.win-x86.msi" -ArgumentList $MSIArguments -passthru | wait-process
```

#### arm64 Processors

[//]: # (```powershell)
[//]: # (winget install AdaptableApps.SourceDynamo)
[//]: # (```)
```powershell
Invoke-WebRequest -Uri "https://releases.adaptableapps.net/sourcedynamo/latest/win-arm64/sourcedynamo.win-arm64.msi" -Outfile "$Env:TEMP\sourcedynamo.win-arm64.msi" && Start-Process "$Env:TEMP\sourcedynamo.win-arm64.msi" -ArgumentList $MSIArguments -passthru | wait-process
```

### Source Dynamo Configuration:

- Open Windows Terminal as `Administrator` and make sure you are on a Powershell tab
- Run the following commands to configure Source Dynamo:
```powershell
sourcedynamo configure
```
  - Answer the questions it asks for your subscription information
  - Close the Administrator Windows Terminal
