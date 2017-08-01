A document with answers for simple questions:

### Which genome assembly / build do you use?

GRCh37/hg18

### How preferred isoforms are determined?

First we check if we can link an isoform to a canonical isoform of a reviewed Uniprot entry (SwissProt). If there are two mRNA sequences mapped to the same canonical SwissProt isoform, we check length of the resulting polipeptide/protein and take the longer one. If lengths are equal, we chose this sequence one which was added to RefSeq database earlier (with lower number in id).