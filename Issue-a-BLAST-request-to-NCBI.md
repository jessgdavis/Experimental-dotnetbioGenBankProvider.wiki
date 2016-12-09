# Issue a BLAST request to NCBI #

To execute a BLAST search request to NCBI, you use an IBlastWebHandler. This example shows how to use the NcbiWebHandler class, but you can pick a different BLAST service or even call your own with the same basic steps.

The returning data will include the hits and high-scoring pairs.

This is a method to get the result stream from a BLAST request

```
#!fsharp
let getBlastResultStream sequences = 
    let doBlastAsync dsequences = async {
        // set up blast request parameters
        let bp = new Blast.BlastRequestParameters(sequences)
        bp.Database <- "nr"
        bp.Program <- BlastProgram.Blastn

        // set up web handler
        let ncbiWebHandler = new NcbiBlastWebHandler(
            EndPoint = @"https://www.ncbi.nlm.nih.gov/blast/Blast.cgi",
            LogOutput = fun str -> Console.WriteLine(str)
        )

        use task = ncbiWebHandler.ExecuteAsync(bp, System.Threading.CancellationToken.None)
        // wait for response to come back before passing along
        Async.AwaitIAsyncResult task
        return task.Result
    }
    
    // Make to call to BLAST synchrnously
    Async.RunSynchronously (doBlastAsync sequences)
```

If you wish to change the parameters of your search, simply alter the bp.Database and bp.Program. If you wish to change any additional parameters, you must identify the key for that parameter from NCBIs documentation, and enter these as an IEnumerable of KeyValue pairs, e.g. if you wish to change the expect value:

```
#!fsharp
let extraparams = [new KeyValuePair<string, string>("evalue","1")]
let bp = new Blast.BlastRequestParameters(sequences, extraparams)
```

This method then parses a BLAST result stream into a BlastResult object, which is the type for interacting with BLAST results.
```
#!fsharp
let getParsedBlastResult (blastResponseStream:Stream) = 
    // need to write to file, then read from file
    let resultStr = blastResponseStream |>
        (fun brs -> 
                use sr = new StreamReader(brs)
                sr.ReadToEnd()
        )

    // blastResponseStream no longer required; close
    blastResponseStream.Close()
    blastResponseStream.Dispose()

    File.CreateText(Directory.GetCurrentDirectory() + "/Data/blastresult.txt") |>
        (fun (rs:string) (f:StreamWriter) ->
            f.AutoFlush <- true
            f.Write(rs)
            // make sure file is appropriately terminated, otherwise all xml will not be written from stream to file
            f.Close()
            f.Dispose()
        ) resultStr

    new FileStream(Directory.GetCurrentDirectory() + "/Data/blastresult.txt", FileMode.Open, FileAccess.Read) |>
        (fun fs ->
            let bParser = new Blast.BlastXmlParser()
            // should only be one result set in stream
            bParser.ParseOne(fs)
        )
```

If you wished to extract all the hits from the BLAST result as the familiar ISequence, you could use this method:

```
#!fsharp
let blastResultAsISeqs (blastResult:BlastResult) = 
    blastResult.Records.[0].Hits 
        |> Seq.map (fun ht -> 
                        let seq = new Sequence(Alphabets.DNA, ht.Hsps.[0].QuerySequence) :> ISequence
                        // Associate the BlastHit with the ISequence so data is not lost
                        seq.Metadata.Add("BlastHit", ht)
                        seq
                    )
```

Used together, this gives you the ability to make a blast request with a given sequence (or set of sequences), and then interact with the hits as ISequences.

```
#!fsharp
let blastResultSeqs = 
    BLAST.getBlastResultStream query
    |> BLAST.getParsedBlastResult
    |> BLAST.blastResultAsISeqs 
```
