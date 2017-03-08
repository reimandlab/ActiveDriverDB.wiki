# Adding new mutations' dataset

## Add source (data) files
It's highly recommended to move all new data files to `website/data/` directory, since it will allow to keep everything in one place and nicely organised. For mutations the best place is `website/data/mutations/` subdirectory.

## Create database schema (models) for your dataset

A model in SQLALchemy is a special class which is used to describe an SQL table in database-agnostic way; it maps entries into instances of this class at runtime. You should familiarize yourself with the concept before continuing; some good-to-start resources are:
* http://docs.sqlalchemy.org/en/latest/orm/tutorial.html#declare-a-mapping
* http://flask-sqlalchemy.pocoo.org/2.1/models/

### Adding models

You should add your model to [`website/models/bio.py`](https://github.com/reimandlab/Visualisation-Framework-for-Genome-Mutations/tree/master/website/models/bio.py) file. You can use just one or more models, as long as you will provide appropriate scripts to handle them (described in the next step). By convention we define only dataset-specific metadata in those models (mutation position, reference and alternative alleles are stored in separate, common table). The main model should inherit from following classes: `MutationDetails` and `BioModel`. These classes define all necessary and common columns, binds and abstract methods.

### Adding basic API

Your model is required to implement following methods:
* `get_value` - which should return a number to be used in needleplot
* `to_json` - which should return JSON serializable representation of the mutation

and two properties:
* `name` - the "display name" (a name that will be visible to the users) 
* `summary` - which should return short JSON serializable summary of the mutation 

### Defining your models

A good example (although complicated) would be a model for inherited mutations:
```python
class InheritedMutation(MutationDetails, BioModel):
    """Metadata for inherited diseased mutations from ClinVar from NCBI

    Columns description come from source VCF file headers.
    """
    name = 'ClinVar'

    # RS: dbSNP ID (i.e. rs number)
    db_snp_id = db.Column(db.Integer)

    # MUT: Is mutation (journal citation, explicit fact):
    # a low frequency variation that is cited
    # in journal and other reputable sources
    is_low_freq_variation = db.Column(db.Boolean)

    # VLD: This bit is set if the variant has 2+ minor allele
    # count based on frequency or genotype data
    is_validated = db.Column(db.Boolean)

    # PMC: Links exist to PubMed Central article
    is_in_pubmed_central = db.Column(db.Boolean)

    clin_data = db.relationship(
        'ClinicalData',
        primaryjoin='foreign(InheritedMutation.id)==ClinicalData.inherited_id',
        uselist=True
    )

    def informative_clin_data(self):
        return [
            entry for entry in self.clin_data
            if entry.disease_name not in (None, 'not provided')
        ]

    def get_value(self, filter=lambda x: x):
        return len(filter(self.informative_clin_data))

    def to_json(self, filter=lambda x: x):
        return {
            'dbSNP id': 'rs' + str(self.db_snp_id),
            'Is validated': bool(self.is_validated),
            'Is low frequency variation': bool(self.is_low_freq_variation),
            'Is in PubMed Central': bool(self.is_in_pubmed_central),
            'Clinical': [
                d.to_json()
                for d in self.informative_clin_data
            ]
        }

    @property
    def summary(self):
        return [
            d.disease_name
            for d in self.informative_clin_data
        ]
```

#### Models for population mutation's details

There is an abstract class for `PopulationMutation` available. It encourages you to define names/descriptions of populations used in your dataset (as a mapping: Python's "dictionary"). It also defines MAF column, which might be used as a default value. If used,`PopulationMutation` supersedes `MutationDetails`.

```python
class ExomeSequencingMutation(PopulationMutation, BioModel):
    """Metadata for ESP 6500 mutation

    MAF:
        EA - european american
        AA - african american
    """
    name = 'ESP6500'

    populations = OrderedDict(
        (
            ('maf_ea', 'European American'),
            ('maf_aa', 'African American')
        )
    )

    maf_ea = db.Column(db.Float)
    maf_aa = db.Column(db.Float)

    def to_json(self, filter=lambda x: x):
        return {
            'MAF': self.maf_all,
            'MAF EA': self.maf_ea,
            'MAF AA': self.maf_aa,
        }
```

Please, notice that there are no explicit definition of `summary` or `get_value` - the default definitions from abstract class `PopulationMutation` are used (both return MAF). Neither MAF is defined explicitly - it has been inherited too.

### Register/classify your model

In `Mutation` model add a column with binding to your mutation details like the following:
```python
meta_somename = mutation_details_relationship('ExomeSequencingMutation')
```
You can choose the name of the column, its better to stick to the 'meta_somename' convention though. As the only argument for `mutation_details_relationship` function use the name of your main (or only) model.

Now, specify that this models should be used as a mutation source and define its "display name" . In `Mutation` model, in `source_fields_names` tuple add a string  with your new dataset, like demonstrated below:

```python
source_field_names = (
    'meta_cancer',
    'meta_inherited',
    'meta_ESP6500',
    'meta_1KG',
    'meta_user', # this one is a special case, not displayed but linking user uploaded datasets
    'meta_somename' # this is your new dataset
)
```

The order matters - the datasets will be displayed in order in user interface.

#### Advanced usage

It is possible to use one-to-many relationship when registering models; this strategy is used e.g. for cancer mutations. It requires defining an additional manager class, which aggregates corresponding entries and exposes the same API (`to_json`, `summary`, `get_value`). Then registration code is:

```python
    meta_cancer = mutation_details_relationship(
        'CancerMutation',
        use_list=True,
        collection_class=CancerMetaManager
    ) 
```

To learn more, check out `CancerMetaManager` source.


## Create an import script

The import scripts for mutations should be placed in [`website/imports/mutations`](https://github.com/reimandlab/Visualisation-Framework-for-Genome-Mutations/tree/master/website/imports/mutations) directory. All scripts placed here will be automatically scanned and added to lists of sources by `manage.py` script.

The name of the script is meaningful - it defines codename for given source. For example, dataset defined in in `esp6500.py` file will be identified as `esp6500` for in-program usage.

### Subclass `MutationImporter` and define required functions 

`MutationImporter` will handle most of the job for you; to make use of this abstract class there are few requirements. To begin with:

1. descendant class has to be named `Importer`,
2. you have to define class variable `model` referring to the main `MutationDetails` model you have created earlier, 
3. you have to define `parse(path)` method which will collect/parse and return all data to be inserted into database,
4. also the default path to your data should be specified in `default_path` class variable,
5. you have to specify `insert_details(your_data_parsed_earlier)` method which will insert new data into database.

Here you can see an example `esp6500.py` file:

```python
from models import ExomeSequencingMutation
from imports.mutations import MutationImporter
from helpers.parsers import parse_tsv_file
from helpers.parsers import gzip_open_text


class Importer(MutationImporter):

    model = ExomeSequencingMutation
    default_path = 'data/mutations/ESP6500_muts_annotated.txt.gz'
    header = [
        'Chr', 'Start', 'End', 'Ref', 'Alt', 'Func.refGene', 'Gene.refGene',
        'GeneDetail.refGene', 'ExonicFunc.refGene', 'AAChange.refGene', 'V11',
        'V12', 'V13', 'V14', 'V15', 'V16', 'V17', 'V18', 'V19', 'V20', 'V21'
    ]
    insert_keys = ('maf_ea', 'maf_aa', 'maf_all', 'mutation_id')

    def parse(self, path):
        esp_mutations = []

        def esp_parser(line):

            metadata = line[20].split(';')

            # not flexible way to select MAF from metadata, but quite quick
            assert metadata[4].startswith('MAF=')

            maf_ea, maf_aa, maf_all = map(float, metadata[4][4:].split(','))

            for mutation_id in self.preparse_mutations(line):

                esp_mutations.append(
                    (
                        maf_ea,
                        maf_aa,
                        maf_all,
                        mutation_id
                    )
                )

        parse_tsv_file(
            path, esp_parser,
            self.header,
            file_opener=gzip_open_text
        )

        return esp_mutations

    def insert_details(self, esp_mutations):
        self.insert_list(esp_mutations)
```

To insert the data `insert_list` method was used; it is implemented in `MutationImporter` and requires `insert_keys` to be defined.

## Migrations

After adding/removing columns you can use automigration to apply the changes to your database. This is quite simple tool and does not handle columns with constraints like foreign keys well (manual innervation is needed in such cases) but does the job most of the time. Before removal of any columns you will be asked for confirmation.

```bash
./manage.py migrate
```


## Run import script

To import mutations from `esp6500` just run:

```bash
./manage.py load mutations --source esp6500
```

You can also trigger removal of given mutation's source by running:

```bash
./manage.py remove mutations --source esp6500
```