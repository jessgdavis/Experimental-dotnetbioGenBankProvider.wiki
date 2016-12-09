Unlike other sequence file formats such as FASTA which are primarily for communicating sequence data, the GenBank (.gbk) document format supports detailed annotation of features such as genes. The sequence produced by a GenBank parser is an object which contains, along with raw sequence data, the full collection of feature annotations. This example shows how to access the annotations. 

First, load a sequence from a GenBank file:

```csharp
let getGenomeSeq fileName =
    let getStream = File.OpenRead(fileName)
    let getParser fileName = fileName |> Bio.IO.SequenceParsers.FindParserByFileName
    getParser(fileName).ParseOne((getStream fileName))
```

Some basic information about the genome can be obtained directly from the ISequence object, but feature annotations are stored in a metadata object within the ISequence. To get a reference to the GenBank metadata:

```fsharp

let metadata = genomeSeq.Metadata["GenBank"] :?> GenBankMetadata
```

> :?> is an F# type downcast, so here we are saying we want the GenBank metadata as a GenBankMetadata object, not as a generic dictionary entry object

The metadata object has several properties that provide more detail about the genome. Investigate by executing these lines in F# interactive:

```fsharp
// Get general information about the sequence.
metadata.Locus
metadata.Accession
metadata.Version
metadata.Definition
metadata.Source.CommonName
metadata.Source.Organism.Species
metadata.Source.Organism.Genus
metadata.Source.Organism.ClassLevels
```

To examine all annotated features in a genome:

```fsharp
let allFeatures = 
    metadata
        |> (fun md -> md.Features.All)
        |> Seq.toList
```

From here if you execute ```allFeatures.[0]``` in F# interactive, you will see information about the first recorded feature in that genbank file.

