# Download a sequence directly from NCBI #

To download a GenBank-formatted genome from the NCBI FTP server, you need to know the name of the folder in which the file is stored and the accession code for the genome.

The below method takes the folder name of the genome you are interested in input, and saves and downloads this file into a data folder. In this case we are downloading from the bacteria/Escherichia_coli folder. 

```
#!fsharp
let downloadAndSaveGenbankFile folderName =
        let remoteUri = "ftp://ftp.ncbi.nlm.nih.gov/genomes/genbank/bacteria/Escherichia_coli/latest_assembly_versions/" 
        let remoteFileName = folderName + "_genomic.gbff.gz"
        Directory.CreateDirectory(Directory.GetCurrentDirectory() + "/Data/")
        use destFile = Directory.GetCurrentDirectory() + "/Data/" + folderName + ".gbk" |> File.Create
        let webClient = new WebClient()
        try 
            use srcStream = remoteUri + folderName + "/" + remoteFileName |> webClient.OpenRead
            use uncompressedStream = new StreamReader(new GZipStream(srcStream, CompressionMode.Decompress))
            uncompressedStream.BaseStream.CopyTo(destFile)
            Console.WriteLine("{0} saved to {1}", folderName, Directory.GetCurrentDirectory() + "/Data/")
        with
            |_ -> failwith "Unable to download and save file"
```

* If you wish to change where the file is saved, change the ```destFile``` binding.
* If you wish to download from a different organism, identify the required filepath on the ncbi ftp server, and change the 'remoteUri' binding to reflect this.

Here is a method which may be helpful - it gets the directory listing from a specified folder and returns it as a list, so you can try to identify file paths from within F# interactive.

```
#!fsharp
let getListOfEcoliFileNamesAsSequence =
        let getStreamOfEcoliFileNames =
            let request = WebRequest.Create("ftp://ftp.ncbi.nlm.nih.gov/genomes/genbank/bacteria/Escherichia_coli/latest_assembly_versions/") :?> FtpWebRequest
            request.Method <- WebRequestMethods.Ftp.ListDirectory
            request.Credentials <- new NetworkCredential ("anonymous","janeDoe@contoso.com");
            let response = request.GetResponse() :?> FtpWebResponse
            Console.WriteLine("Directory List Complete, status {0}", response.StatusDescription)
            response.GetResponseStream()
        seq { 
                use reader = new StreamReader(getStreamOfEcoliFileNames)
                while not reader.EndOfStream do 
                    yield reader.ReadLine()
                getStreamOfEcoliFileNames.Close()
                getStreamOfEcoliFileNames.Dispose()
            }
```

###Notes:###

* If the file is very large or you are developing an interactive application, you can use the WebClient's OpenReadAsync method to do a non-blocking download.

* The parser can be used in several ways to access data. In this example, we use a StreamReader to access the downloaded data stream.

* A file may contain more than one sequence, so the Parse operation produces a list of sequences. In this case, we know there is only sequence, so we use FirstOrDefault() to grab the first element of the list.