# Using .NET Bio in F# #

[Back home](Home)

## General Comments ##
Whenever you intend to use .NET Bio with F#, first ensure that the Bio.Core package has been correctly installed, as outlined here: [windows](Windows setup) or [mac](Mac setup)

## The F# file types ##
In a new F# console application, you will find two key file types *fs* and *fsx*. F# program files (.fs) are similar to typical C# files, and require a main method, with an ``` [<EntryPoint>]``` annotation. Code written in these files can be run and debugged using the traditional methods.

F# interactive files (fsx) are typically used for writing scripts. F# interactive allows you to run code line-by-line and get immediate feedback, which is ideal for drilling down into data with immediate feedback. There are a few steps to getting F# interactive correctly configured; follow these steps each time you start a new interactive session and you should have no problems:

1. In solution explorer, right click on the references for the project you are working on, and click 'send references to F# interactive'. This will ensure that all the required assemblies are available in your interactive session.

2. At the very beginning of your fsx file, include the following:

```
#!fsharp
#r "../packages/FSharp.Data.2.3.2/lib/net40/FSharp.Data.dll"
#r "../packages/NetBioCore.PCL.2.0.150722/lib/net45/Bio.Core.dll"
```

> depending on what you're working with, you may get errors in the F# interactive (fsi) window telling you that you need to reference certain assemblies. You can do this like so:

```
#!fsharp 
#r "System.IO"
#r "System.Collections"
```

## Possible problems ##
* You are getting a "the namespace or module x is not defined" error  
  >the order of files in F# is important, try right clicking and pressing 'move up' or 'move down' to make sure file dependencies are in the right order
* You have written your own logic in a separate file and would like to use it in a F# interactive session  
  > ```#load yourmodulename ```
