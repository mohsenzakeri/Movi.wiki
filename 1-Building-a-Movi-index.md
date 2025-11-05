Movi builds an index on a single or a collection of fasta files.  The index then may be used for different types of queries. The main command for building the Movi index is the following:
```
movi build -i <index dir> -f <fasta file>
```

In the case you want to provide a list of fasta files, please use a text file and put the address of each file in a single line. Then, provide that text file with `-l` flag instead of the `-f` flag in the build command:

```
movi build -i <index dir> -l <fasta list file>
```


## Preprocessing steps in movi
Building the Movi index requires preprocessing steps which are handled internally by the main `movi` executable. Here, you can find more details about these steps in case you want to perform them separately.

### Preparing the fasta
Movi index also expects a fasta entries that only includes the upper-case of the main 4 DNA characters (A, C, G, and T). The `prepare` step substitutes all the lower-case characters to upper case. It also substitutes any non ACGT characters with A.

The Movi index built on both the forward and reverse complement of the input sequences. 

### Computing the BWT and the thresholds
Movi first uses the [pfp-thresholds](https://github.com/maxrossi91/pfp-thresholds) software to build the Burrows Wheeler Transform of the concatenated text. This software also produces a special data structure which is called `thresholds`

### The splitting vector for special indexes
Furthermore, for special variants of index (the `split` and `constant` modes), Movi uses the [r-permute](https://github.com/drnatebrown/r-permute) implemented by Nate Brown, to get the splitting bit vector based on the strategy introduced by Nishimoto and Tabei. 

