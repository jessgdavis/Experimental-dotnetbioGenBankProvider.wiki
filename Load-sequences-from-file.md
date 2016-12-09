# Load Sequences From a File
[Back Home](Home)

To load sequences from a file-based format you need a parser. Given a filename you can locate the parser associated with it pretty easily:

```
#!fsharp
let myParser = Bio.IO.SequenceParsers.FindParserByFileName fileName
```

You can also deliberately create the parser if you know the exact type you want:

```
#!fsharp
let myParser = new Bio.IO.FastA.FastAParser(); 
```

Once you have the parser, you can then either pass it a Stream from your given platform, or use the extension methods to work with files or IStorageFile on Windows 8. 

The following method gets a stream from a file, finds the correct parser for that fileType, and returns a parsed ISequence for the first sequence (usually a genome) in the file.
If you wish to parse all sequences, use ```getParser(fileName).Parse(getStream fileName)```, though your return type will now be some IEnumerable collection of ISequences.

```
#!fsharp
// Method to get the genome sequence contained in a file specified by the fileName parameter
let getGenomeSeq fileName =
    let getStream = File.OpenRead(fileName)
    let getParser fileName = fileName |> Bio.IO.SequenceParsers.FindParserByFileName
    getParser(fileName).ParseOne((getStream fileName))
```