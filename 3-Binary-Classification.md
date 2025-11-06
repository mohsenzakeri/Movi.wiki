You can apply different classification schemes on the pseudo matching lengths produced by Movi to determine whether the read is found in the index or not.
However, Movi implements the binary classification scheme adopted from the [SPUMONI](https://github.com/oma219/spumoni/tree/main) software written by Omar Y. Ahmed. More details about the classification strategy can be found in the [SPUMONI 2 paper](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-023-02958-1).

### Building the null database
To use the in-built classification scheme in Movi the null database is required. This database consists of multiple files:
```
null_reads.fasta
movi.pml.nulldb
movi.zml.nulldb
```

The null database files are built by default in Movi 2.0.0 or later version. However, if for any reason it's not there, first make sure the `ref.fa` exists in <index dir>, then run:
```
./movi null --index <index dir> --gen-reads
```

### The binary classification step
Then you should pass the `--classify` flag to the query step:
```
./movi query --index <index directory> --read <reads file> --classify
```
Then, a file called `<reads file>.<index type>.<query type>.report` will be generated with 5 columns:
```
read id: the read name or id
status: whether the read is found or not present
avg max-value: average of the max PML found in each window
above thr: how many windows have a mx PML above the threshold -- the threshold is determined from a null distribution
below thr: how many windows have a mx PML below the threshold
```

If you want to do classification on an existing `bpf` file which includes the matching lengths, you can pass the `--classify` flag to the `view` command.