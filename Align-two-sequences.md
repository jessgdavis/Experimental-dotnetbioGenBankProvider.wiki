# Align two sequences #

[Back Home](Home)

To align two sequences, pick the aligner you'd like to use, set it up with parameters and then call the Align method, passing your sequences.

```
#!fsharp

open Bio
open Bio.Algorithms.Alignment
open Bio.SimilarityMatrices

// Create two sequences; normally you'd have this already.
let dna1 = new Sequence(Alphabets.AmbiguousDNA, "ACTGAAGGATATTA")
let dna2 = new Sequence(Alphabets.AmbiguousDNA, "ACTGTCCTAGATATTA")

// Pick our aligner; there are several to choose from; all in the 
// Bio.Algorithms.Alignment namespace.
ler algo = new Bio.Algorithms.Alignment.NeedlemanWunschAligner() 

// Setup the aligner with appropriate parameters
algo.SimilarityMatrix <- new SimilarityMatrix(
                     SimilarityMatrix.StandardSimilarityMatrix.AmbiguousDna)
algo.GapOpenCost <- -6
algo.GapExtensionCost <- -1

// Execute the alignment.
let results = algo.Align(dna1, dna2)

// Display / Process the results.
Console.WriteLine("Pairwise Alignment: " + results.Count + " result entries")
results 
|> Seq.iter (fun ispa -> 
     Console.Write(ipsa.ToString())
     Console.WriteLine("Processing Pairwise Alignments: " 
                                  + ipsa.PairwiseAlignedSequences.Count 
                                  + " entries"))
    ispa.PairwiseAlignedSequences
    |> Seq.iter (fun pas -> Console.Write("Alignment Score:" + pas.Metadata["score"].ToString()))

```

