By default, document IDs are between 1 to number of documents based on the order that the documents are observed.

If an additional file `ref.fa.doc_ids` is 

For taxonomic classification, the LCA of `document id` and `secondary document id` will be computed. If `secondary document id` is 0, it means there was no secondary match, so the read will be classified to `document id` only. `document id` equal to 0 means that the read was unclassified.

