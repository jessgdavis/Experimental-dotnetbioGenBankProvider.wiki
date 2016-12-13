A sample script file to use the .NET Bio GenBank type provider might look like so:

```fsharp

#I "../../bin/Experimental-dotnetbioGenBankProvider"

#r "Bio.Core.dll"
#r "Experimental-dotnetbioGenBankProvider.dll"

type genome = Bio.FSharp.Experimental.GenBankProvider< @"NC_012686-Chlamydia trachomatis.gbk" >

genome.Accession

```

This script file can be found [here](https://github.com/jessicagrace17/Experimental-dotnetbioGenBankProvider/blob/master/docs/files/example.fsx) and the sample data file can be found [here](https://github.com/jessicagrace17/Experimental-dotnetbioGenBankProvider/blob/master/docs/files/NC_012686-Chlamydia%20trachomatis.gbk)

Note that the path structure above assumes that you are executing the script from within the /docs/files directory of this repository. If this is not the case, you will need to alter the path in the `#I ../../bin/Experimental-dotnetbioGenBankProvider` command, as well as the path to the data in `type genome = Bio.FSharp.Experimental.GenBankProvider< @"NC_012686-Chlamydia trachomatis.gbk" >`