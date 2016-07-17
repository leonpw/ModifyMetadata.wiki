#Welcome to the ModifyMetadata wiki!

##What is it:

A console line application to change the modified date. It changes the created date, modified date and accessed date of all the files and directories in the directory specified.

##How to use:


ModifyMetadata 1.0.0.0
Copyright c  2016

  -d, --dateTime    (Default: null ) DateTime to set date to.

  -i, --inputDir    Required. Input directory to change.

  -v                Print details during execution.

  --help            Display this help screen.

##Example:

ModifyMetadata.exe -i "C:\Users\leonp\Documents\Visual Studio 2015\Projects" -d "2016/8/21 19:01"
