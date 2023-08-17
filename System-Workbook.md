![Source Dynamo Code Automation Wiki](https://adaptableapps.net/images/Source_Dynamo_Logo_White_On_Black.svg)

## System Workbook

Source Dynamo works with a data source as the central means with which to generate code.
At the moment Excel is the only supported source - but more sources will be added in the future (e.g. Google Sheets).
You need to create a new Excel Workbook in a folder in your systems git/mercury/svn repo so that it forms part of your source control.
It is recommended that the workbook is named `{{SystemCode}}.code.gen.data_{{SystemNameFileNameFriendly}}_{{SystemVersionPaddedFileNameFriendly}}.xlsx`
The only Worksheet that is mandatory is one called `Config`:

### Config
* SystemCode
  * The system code you have chosen for your system
* SystemName
  * The name of your system
* SystemNameFileNameFriendly
  * SystemName formatted to be file name friendly
* SystemVersion
  * the version of this system data contained in this workbook
* SystemVersionPaddedFileNameFriendly
  * CsSystemVersion formatted to be file name friendly
* SystemCodeRootPathEnvironmentVariable
  * The name of the environment variable that contains the path to the root folder of your system. (usually {{SystemCode}}_ROOT)) 
* SystemVersionIsReady
  * A flag to indicate if the system is ready to be generated. (usually set to false until you have completed populating the workbook)

### Additional Worksheets:
  - You are then able to add your own worksheets to the workbook to be able to pre-pid your system with your own data.
  - The data you put on the additional worksheets can be anything as long as:
    - The first row is reserved for the headers of the columns
    - The first column of every sheet is called `Id` TODO: Confirm it has to be called `Id` ???
  - Normally you would have a sheet for every `Model` in your System, with every row (after the header row) representing a row of data for that model
  - You can then use this data to generate whatever code (or config files or project files or any type of text file)

### Example
[System Workbook Example](https://github.com/AdaptableApps/sourcedynamo/examples/dotnet/weatherit/src/weatherit.code.gen/wi.code.gen_WeatherIt_0001.1001.1001.xlsx)
