![Source Dynamo Code Automation Wiki](https://adaptableapps.net/images/Source_Dynamo_Logo_White_On_Black.svg)
## Setup macOS for development

### Getting started

Development of systems built with on Source Dynamo is supported on macOS, Linux and Windows 10/11 operating systems.

`Note:`
- See below for detailed compatibility, as not all platforms projects can be built on all operating systems due to restrictions in the build tools that are beyond our control
- Please ensure all files you create are encoded as `UTF-8` and `LF` line endings for cross platform compatibility.

## Setting up macOS for development

- Iterm2 terminal (Highly recommended for productivity):
  * https://iterm2.com (free version is fine)

### Source Dynamo Installation:

Run the following commands to install Source Dynamo in your chosen Terminal

#### Intel/Amd Processors

```shell
export SD_OS_AND_PROCESSOR=osx-x64 &&
cd $HOME &&
sudo wget "https://releases.adaptableapps.net/sourcedynamo/latest/$SD_OS_AND_PROCESSOR/_install_aa_product.sh" -r -O install_aa_product.sh &&
sudo chmod +x install_aa_product.sh &&
sudo ./install_aa_product.sh "Source Dynamo" "sourcedynamo" "$SD_OS_AND_PROCESSOR"
```

#### Apple Silicon M1,M2 etc (Arm64) 

```shell
export SD_OS_AND_PROCESSOR=osx-arm64 &&
cd $HOME &&
sudo wget "https://releases.adaptableapps.net/sourcedynamo/latest/$SD_OS_AND_PROCESSOR/_install_aa_product.sh" -r -O install_aa_product.sh &&
sudo chmod +x install_aa_product.sh &&
sudo ./install_aa_product.sh "Source Dynamo" "sourcedynamo" "$SD_OS_AND_PROCESSOR"
```

### Source Dynamo Configuration:

- Open your chosen Terminal
- Run the following commands to configure Source Dynamo:
```shell
sudo sourcedynamo configure
```
- Answer the questions it asks for your subscription information
- Now you are ready to start [Code Generation](https://github.com/AdaptableApps/sourcedynamo/wiki/Code-Generation)
