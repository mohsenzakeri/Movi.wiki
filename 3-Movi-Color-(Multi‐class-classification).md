> **Important**: The following instructions work with Movi [`v1.2.0`](https://github.com/mohsenzakeri/Movi/releases/tag/v1.2.0) or later.

## Assigning Documents

Movi allows indexing reference sequences either from a list of FASTA files or a single FASTA file:

- If the index is built using a list of FASTA files (`--list <list of fastas>`), **each FASTA file is treated as a separate document**.
- If the index is built using a single FASTA file (`--fasta <fasta file>`), **each FASTA entry (i.e., each record starting with `>`)** is treated as a separate document.

By default, document IDs are assigned based on the order of the input (starting from 1 up to the number of documents). All documents are **concatenated into a single string** before the index is built.

Movi generates a file named `ref.fa.doc_offsets`, where each line represents the last offset **plus one** for the corresponding document in the concatenated text.

You can use custom document IDs by providing a custom `ref.fa.doc_ids` file (e.g., using taxonomy IDs). In this case, you must also provide an updated `ref.fa.doc_offsets` file, which indicates the ending offset (plus one) for each document in the concatenated sequence.

#### Example

Given the following documents:

```
D1 = AGCCCT
D2 = AGCCCT
D3 = AGGCCCC
```

After appending reverse complements, the full concatenated string becomes:

S = AGCCCT<u>AGGGCT</u>AGCCCT<u>AGGGCT</u>AGGCCCC<u>GGGGCCT</u>$

(Reverse complement regions are shown underlined.)

Default `ref.fa.doc_offsets`:

```
12
24
38
```

To use custom document IDs such as `[47, 17, 27, 41]` with corresponding offsets `[10, 20, 30, 38]`, your files would look like:

**ref.fa.doc_ids**
```
47
17
27
41
```

**ref.fa.doc_offsets**
```
10
20
30
38
```

This customization is particularly useful for tasks like **taxonomic classification**, where document IDs can correspond to taxonomy IDs.

Documents can span multiple non-contiguous ranges in the concatenated string. For example, if:

```
doc_ids = [47, 17, 47]
doc_offsets = [10, 20, 38]
```

Then:

- `S[0..9]` → Document 47  
- `S[10..19]` → Document 17  
- `S[20..37]` → Document 47  

This allows sequences from the same document (e.g., all genomes from one species) to appear in different parts of the FASTA file.

---

## Interpreting Movi Color Results

The query output from `Movi Color` is a CSV file with three columns:

```
read_name, document, document_secondary
```

To perform taxonomic classification, compute the **Lowest Common Ancestor (LCA)** of `document` and `document_secondary` using a taxonomy tree. You can use the provided script [`lca_classification.py`](https://github.com/mohsenzakeri/Movi/blob/movi-color/src/lca_classification.py) to do this:

```bash
python lca_classification.py <tree file> <movi color results>
```

- `<tree file>` should be the taxonomy tree downloaded via Kraken2.
- `<movi color results>` is the CSV output from Movi Color.

**Special cases**:

- If `document_secondary` is `0`, there was no secondary match. The read will be classified to `document` only.
- If `document` is `0`, the read is considered **unclassified**, and the resulting `lca` will also be `0`.

