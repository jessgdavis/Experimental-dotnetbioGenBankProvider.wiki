# Save Sequences to a File #

[Back Home](Home)

To save a set of sequences to a file, you need a file formatter. You can identify the available formatters for sequences using the SequenceFormatters class by either filename or format name:

```
#!fsharp
let filename = "output.fa";
let formatter = SequenceFormatters.FindFormatterByFileName filename
```

If it returns null, then the formatter could not be identified by the filename. You can also create a formatter directly if you know exactly what format you want to use, for example to use Fasta:

```
#!fsharp
let formatter = new Bio.IO.FastA.FastAFormatter();
```

Once you have the formatter and the sequences you can persist either to a Stream by calling the Write method, or use the platform-specific extension methods to work with the file APIs available for your platform.

Here is an example method to create a FASTA format file:

```
#!fsharp

let writeToFile fileName (sequences : ISequence) = 
    let formatter = Bio.IO.FastA.FastAFormatter()
    using (formatter.Open(fileName)) (fun file -> formatter.Format(sequences))

```