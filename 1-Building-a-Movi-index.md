Movi builds an index on a single or a collection of fasta files.  The index then may be used for different types of queries. The main command for building the Movi index is the following:
```
movi build -i <index dir> -f <fasta file>
```

In the case you want to provide a list of fasta files, please use a text file and put the address of each file in a single line. Then, provide that text file with `-l` flag instead of the `-f` flag in the build command:

```
movi build -i <index dir> -l <fasta list file>
```


## Preprocessing steps in Movi
Building the Movi index requires preprocessing steps which are handled internally by the main `movi` executable. Here, you can find more details about these steps in case you want to perform them separately.

### Preparing the fasta
Movi index also expects a fasta entries that only includes the upper-case of the main 4 DNA characters (A, C, G, and T). The `prepare` step substitutes all the lower-case characters to upper case. It also substitutes any non ACGT characters with A.

The Movi index built on both the forward and reverse complement of the input sequences.  This step creates the `rc` strand of every fasta entry and puts in the output reference file.

If requested (the `--separators` flag), this step also adds separators at the end of each fasta entry. The separators are required for Movi queries that are based on bidirectional backward search (e.g., mem finding and kmer search queries).

As an example, we show the content of a fasta file before and after applying the prepare step (The `--separators` flag is also passed).

before:
```
>seq1
CGCGCGAAAG
>seq2
accacccggn
```
after:
```
>seq1
CGCGCGAAAG%
>seq1_rev_comp
CTTTCGCGCG$
>seq2
ACCACCCGGA%
>seq2_rev_comp
TCCGGGTGGT%
```

You may run this step separately using the `bin/move-prepare-ref` binary:
```
Usage: movi-prepare-ref <input> <output fasta> [list] [separators]
```
The `<input>` may be either a single fasta file or a text with every line being the address of a fasta file. In the case of the list file, the list flag should be passed at the end of the command.

### Computing the BWT and the thresholds
Movi first uses the [pfp-thresholds](https://github.com/maxrossi91/pfp-thresholds) software to build the Burrows Wheeler Transform of the concatenated text. This software also produces a special data structure which is called **thresholds**. The thresholds are only required for some Movi queries that are based on PMLs (pseudo matching lengths).

To only run the `pfp-thresholds` step separately, use:
```
./external_repos/pfp-thresholds-build/pfp_thresholds -f --compress <fasta file>
```
The `<fasta file>` must be the output of the `prepare` step.

The output of the `pfp-thresholds` must must include the following:
```
<fasta file>.bwt.heads
<fasta file>.bwt.len
<fasta file>.bwt.thr_pos
```
If some of these files are not produced, something is wrong. In that case, you should look at the log file for more information: `<fasta file>.thr.log`

In case you want to be able to better debug this step, you should include `-k` flag to keep all the intermediate files. The most important intermediate files are `<fast file>.dict` and `<fasta file>.parse`. If you have successfully build these files, you can always resume the rest of the program by adding the `--skip-parsing` flag to the `pfp-thresholds` step:
```
./external_repos/pfp-thresholds-build/pfp_thresholds -f --compress -k --skip-parsing <fasta file>
```

**The splitting vector for special indexes**

For special variants of index (the `split` and `constant` modes), Movi uses the [r-permute](https://github.com/drnatebrown/r-permute) implemented by Nate Brown, to get the splitting bit vector based on the strategy introduced by Nishimoto and Tabei. 

## The Movi build step

### Building with `bin/movi-xxx` binaries
If you have successfully built the `<fasta file>.bwt.heads`, `<fasta file>.bwt.len`, and `<fasta file>.thr_pos`, you can use one of the `movi-xxx` binaries (depending the index mode you choose) in the bin directory to run the build step separately. For example, you can build a `blocked-thresholds` index by running:
```
./bin/movi-blocked-thresholds build -f <fasta file> -i <index dir>
```

### Building with main movi binary
Alternatively, if you place the <fast file> and the `pfp` output file in the index directory, you can use the main `movi` binary to run the build step by skipping the preprocessing steps using: `--skip-prepare` and `--skip-pfp`

For example, if you put have these files in the index directory (note that the name of the fasta file has to be `ref.fa` in this scenario):
```
ref.fa
ref.fa.bwt.heads
ref.fa.bwt.len
ref.fa.thr_pos
```
Then, run:
```
movi build -f dummy -i <index dir> --skip-prepare --skip-pfp
```
Note that this binary assumes the preprocessed files are always in the <index dir> with the special naming format described above. So, it doesn't matter what you pass to the `-f` flag anymore.