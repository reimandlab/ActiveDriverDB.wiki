# Adding new mutations' dataset

## Add source (data) files
It's optional to move your files with original data to `website/data/` directory but is highly recommended, since it will allow to keep all data in one place and nicely organised. For mutations the best place is `website/data/mutations/` subdirectory.

## Create database schema (models) for your dataset

A model in SQLALchemy is a special class which is used to describe database table in database-agnostic way and map entries into instances of this class at runtime. You should familiarize yourself with the concept before continuing; some good-to-start resources are:
* http://docs.sqlalchemy.org/en/latest/orm/tutorial.html#declare-a-mapping
* http://flask-sqlalchemy.pocoo.org/2.1/models/

### Adding model
You should add your model to [`website/models.py`](https://github.com/reimandlab/Visualisation-Framework-for-Genome-Mutations/tree/master/website/models.py) file. You can use just one or more models, as long as you will provide appropriate scripts to handle them (described in the next step). By convention we define only dataset-specific metadata in those models (mutation position, reference and alternative alleles are stored in separate, common table). The main one should inherit from mutations should inherit from following classes: `MutationDetails` and `BioModel`. These classes define all necessary and common columns, binds and abstract methods.

### Defining your data

TBD

### Adding basic API

Your model is required to implement following methods:
* `get_value` - which should return number representing value to be used in needleplot
* `to_json` - which should return JSON representation of the mutation

### Register/classify your model

In `Mutation` model add a column with binding to your mutation details like the following:
```python
meta_somename = mutation_details_relationship('ExomeSequencingMutation')
```
You can choose the name of the column, its better to stick to the 'meta_somename' convention though. As the only argument for `mutation_details_relationship` function use the name of your main (or only) model.

Now, specify that this models should be used as a mutation source and define its "display name" (a name that will be visible to the users). In `Mutation` model, in `source_fields` ordered dictionary add a tuple with your new dataset, like demonstrated below:

```python
source_fields = OrderedDict(
    (
        ('TCGA', 'meta_cancer'),
        ('ClinVar', 'meta_inherited'),
        ('ESP6500', 'meta_ESP6500'),
        ('1KGenomes', 'meta_1KG'),
        ('Display name of your dataset', 'meta_somename'),
    )
)
```

The order matters - the datasets will be displayed in order in user interface.

## Create an import script

The import scripts for mutations should be placed in [`website/mutation_import/`](https://github.com/reimandlab/Visualisation-Framework-for-Genome-Mutations/tree/master/website/mutation_import) directory. All scripts placed here will be automatically scanned and added to lists of sources by `db_create.py` script.

The name of the script is meaningful - it defines codename for given source. For example, dataset defined in in `esp6500.py` file will be identified as `esp6500` for in-program usage.

### Define import function

TBD

## Run import script

To import mutations from `esp6500` just run:

```bash
python3 db_create.py --load_mutations --mutation_sources esp6500
```

You can also trigger removal of given mutation's source by running:

```bash
python3 db_create.py --load_mutations --mutation_sources esp6500
```