# Create a new Sequence
[Back Home](Home)

To create a genomic sequence, you use the Bio.Sequence class. These are read-only, in-memory arrays of data with an associated alphabet

There are different sequence implementations available, and the sequence concept is abstracted through an interface ISequence which should be used when passing sequences around.

```
#!fsharp

let newSeq = new Bio.Sequence(Bio.Alphabets.DNA, "AGCGTCCATG")
```

-------

If you execute the above code in F# interactive and then query the variable, you will see the following:

```
#!fsharp

val newSeq : Bio.Sequence
                > newSeq;;
                val it : Bio.Sequence = seq [65uy; 71uy; 67uy; 71uy; ...]
```


In order to view the sequence again as a string, execute the following in F# interactive:


```
#!fsharp

newSeq.ConvertToString();;
```

Which will show:

```
#!fsharp

val it : string = "AGCGTCCATG"
``` 