![Source Dynamo Code Automation Tool Wiki](https://www.adaptableapps.net/images/Source_Dynamo_Logo_White_On_Black.svg)

## Code Generation

Source Dynamo allows for cross-platform and tech stack agnostic code generation

Please ensure you have followed the instructions for your chosen operating system from the Home page.

In order for Source Dynamo to generate code you need first a [System Workbook](https://github.com/AdaptableApps/sourcedynamo/wiki/System-Workbook)

Then you will need to create files in-place throughout your code base.
You can create as many as you need, even multiple ones in the same folder for different types of files you are generating.

There are 3 types of files
  - `*.template`
    - Template for once only generated files
    - You can have any text in here you like
    - The fields you want to replace should match what you have in the `.g.config.json` for the `find` elements e.g. `{{Code}}`
    - Example of this type of file found here : `TODO`
- `*.g.template`
    - Template for once only generated files
    - You can have any text in here you like
    - The fields you want to replace should match what you have in the `.g.config.json` for the `find` elements e.g. `{{Code}}`
  - Example of this type of file found here : `TODO`
  - `.g.config.json`
    - This file allows you to configure the code generation for a particular fileset
    - It allows you specify fields to replace and where to get the data from in your System Workbook
    - It is very flexible and allows nesting of elements so you can replace data within data within data
    - Example of this type of file found here : `TODO`

Once you have all set of these files in place you are ready to run the code generator.

### NB:
- if your chosen tech stacks projects are set to output `json` files into your build folders then you either need to:
  -  Configure your projects to exclude the `*.g.config.json` files
  -  Or you need run a clean script to remove the build output folders before running the code generator
- Its also good practise to commit your changes to your chosen source control before running the code generator in-case you have configured something incorrecly and you end up changing or replacing files you didn't intend to.

You to do the following to the code generation command before running the code generator:
- Replace `{{SystemCode}}` with your chosen SystemCode you have put in your workbook on the `Config` Worksheet
- Set an local environment variable called `${{SystemCode}}_PATH_TO_CODE_GEN_DATASOURCE_FILE` to whatever the full path and file name is to your System Workbook
- You specify folder names you want to exclude through the `excludedfolders` parameter. You can specify multiple folder names by using the `|` delimiter

To run the code generator open your chosen `Terminal` app and run the following command:
```shell
sourcedynamo action=codegen codegendatafile=${{SystemCode}}_PATH_TO_CODE_GEN_DATASOURCE_FILE excludedfolders="bin|obj"
```
