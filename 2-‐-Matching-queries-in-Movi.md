- Passing `-o <output prefix>` is optional. If it is not provided, the address of reads file will be used as the output prefix.
- If no query type is passed, the program computes pseudo matching lengths (pml). We show a full list of all the query types below.
- `mem` and `kmer` queries require an `ftab` built in the `<index dir>`.
- We recommend setting the `ftab-k` to 12 for the best balance between performance and memory usage.

### pml: pseudo matching lengths (default query): `--pml`
```
movi query -i <index dir> -r <reads file> -o <output prefix> --pml
```
### zml: ziv-merhav matching lengths `--zml`
```
movi query -i <index dir> -r <reads file> -o <output prefix> --zml
```
#### count `--count`
```
movi query -i <index dir> -r <reads file> -o <output prefix> --count
```

### mem finding `--mem`
```
movi query -i <index dir> -r <reads file> -o <output prefix> --ftab-k <value> --mem
```
### k-mer queries
#### k-mer presence/absence `--kmer`
```
movi query -i <index dir> -r <reads file> -o <output prefix> --ftab-k <value> -k <value> --kmer
```
#### k-mer count `--kmer-count`
```
movi query -i <index dir> -r <reads file> -o <output prefix> --ftab-k <value> -k <value> --kmer-count
```

