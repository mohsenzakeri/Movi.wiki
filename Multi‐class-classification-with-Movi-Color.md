By default, document IDs are between 1 to number of documents based on the order that the documents are observed.

Custome IDs can be used if an additional file `ref.fa.doc_ids` paired with a `ref.fa.doc_offsets` is provided in the `index directory`.

For taxonomic classification, the LCA of `document id` and `secondary document id` will be computed. If `secondary document id` is 0, it means there was no secondary match, so the read will be classified to `document id` only. `document id` equal to 0 means that the read was unclassified.

