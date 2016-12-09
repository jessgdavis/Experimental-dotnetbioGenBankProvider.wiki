At this stage, the type provider has not been released as there is some further work to be done. However, it is still possible to use the type provider by following these steps:

1. Download or clone this repository
2. Change into the directory Experimental-dotnetbioGenBankProvider
3. Build the project
   * on Windows:   `build.cmd`
   * with Mono:    `build.sh`
4. There should now be a /bin/Experimental-dotnetbioGenBankProvider directory under the top Experimental-dotnetbioGenBankProvider directory. Copy the full path to this directory.
5. Create a new FSharp script that looks like this:
   
   ```fsharp
   // This adds the folder to the path for this interactive session
   #I "full\path\to\Experimental-dotnetbioGenBankProvider"
   
   // Now we reference the Bio.Core dll and the Experimental-dotnetbioGenBankProvider dll
   #r "bin\Experimental-dotnetbioGenBankProvider\Bio.Core.dll"
   #r "bin\Experimental-dotnetbioGenBankProvider\Experimental-dotnetbioGenBankProvider.dll"

   // We are then free to use the type provider - you initalize it for a given GenBank file like so:
   type mygenome = Bio.FSharp.Experimental.GenBankProvider<"path\to\mygenomefile.gbk">

   // Then we could browse through the coding sequences in this genome...
   mygenome.CDSS.
   
   // We can look at another GenBank file
   type myothergenome = Bio.FSharp.Experimental.GenBankProvider<"path\to\myothergenomefile.gbk">

   ```