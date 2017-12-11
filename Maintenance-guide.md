### Updating gene lists

0. Use data exported [as described in here](https://github.com/reimandlab/ActiveDriverDB/wiki/Exporting-and-publishing-data#export-data) to run ActiveDriver and save `results$fdr` data frame as a tab-separated file.

1. Replace the relevant file referred in `active_driver_gene_lists()` in `imports/protein_data.py` or change the paths to point to the updated one.

2. Remove old gene lists:
```bash
./manage.py remove protein_related -m GeneListEntry GeneList
```
3. Load the new lists:
```bash
./manage.py load protein_related -i active_driver_gene_lists
```
4. Commit the changes.