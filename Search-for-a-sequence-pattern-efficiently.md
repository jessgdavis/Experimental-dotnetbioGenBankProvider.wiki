# Search for a sequence pattern efficiently #

There is a Boyer-Moore search algorithm in .NET Bio, as well as support for Suffix Trees which are good for this sort of thing. 

They are both located in the Bio.Algorithms.StringSearch namespace. You could use it like this:

```
#!fsharp
let sequence = new Sequence(Alphabets.AmbiguousDNA, "AGCTAGGTAGCTCAAAAAAGGG")
let searcher = new BoyerMoore()

searcher.FindMatch(sequence, "*GCTCA*GGG")
|> Seq.iter (fun pos -> Console.WriteLine("Found Match at: {0}", pos))

```

