## Making queries and debugging

`ipython3` is recommended tool to perform interactive scripting on server e.g. for cherry-picking specific information. Following steps describe typical application of this tool with the framework; let's find all proteins associated with acetylation sites:

### Running `ipython3`

Firstly, you should enable you virtual environment (as it is described in deployment instruction) and enter `website` directory.

```bash
source virtual_environment/bin/activate
cd website
```

Afterwards just type `ipython3` and you are ready to go.

### Initialization, getting models

To start up, you have to import `create_app` factory from `app` module and create `app` instance to initialize all necessary bindings and connecting to appropriate database. You can turn off statistics as this module won't be needed and takes some time to calculate/load.

```python
from app import create_app
app = create_app(config_override={'LOAD_STATS': False})
```

When done, import models you want to work with. If not decided yet, you can use Python's syntax: `from models import *` to import everything.

```python
from models import Site
```

## Making queries & getting the data
Now we can run a query, using sqlalchemy [querying system](http://docs.sqlalchemy.org/en/latest/orm/tutorial.html#querying):
```python
from sqlalchemy.core import and_
sites = Site.query.filter(
    and_(Site.kinases.any(), Site.type.like('%acetylation%'))
).all()
```

Let's check how many sites we have:
```python
print(len(sites))
```
The result is 324, so there are 324 acetylation sites with at least one kinase associated.

What's important, you can check the actual SQL query before executing it. Just do not type `.all()` (or similar) and print the result. Moreover, you can write plain SQL queries using special sqlalchemy functions. It can be done either with [textual queries](http://docs.sqlalchemy.org/en/latest/orm/tutorial.html#using-textual-sql) or by telling an engine to [execute SQL](http://docs.sqlalchemy.org/en/latest/core/connections.html#basic-usage) statements.

### Post-processing

Now you can work with retrieved objects as with usual Python class instances.

```python
proteins_acssociated_with_acetylation_sites = set()
for site in sites:
    for kinase in site.kinases:
        if kinase.protein:
            proteins_acssociated_with_acetylation_sites.add(kinase.protein)
```

```python
print(proteins_acssociated_with_acetylation_sites)
```
It gave us 27 proteins associated with acetylation sites:

```python
{<Protein NM_012231 with seq of 1719 aa from PRDM2 gene>,
 <Protein NM_005030 with seq of 604 aa from PLK1 gene>,
 <Protein NM_002758 with seq of 335 aa from MAP2K6 gene>,
 <Protein NM_001514 with seq of 317 aa from GTF2B gene>,
 <Protein NM_145331 with seq of 607 aa from MAP3K7 gene>,
 <Protein NM_003884 with seq of 833 aa from KAT2B gene>,
 <Protein NM_001145415 with seq of 1292 aa from SETDB1 gene>,
 <Protein NM_002392 with seq of 498 aa from MDM2 gene>,
 <Protein NM_004424 with seq of 785 aa from E4F1 gene>,
 <Protein NM_003491 with seq of 236 aa from NAA10 gene>,
 <Protein NM_182710 with seq of 547 aa from KAT5 gene>,
 <Protein NM_001429 with seq of 2415 aa from EP300 gene>,
 <Protein NM_001282166 with seq of 424 aa from SUV39H1 gene>,
 <Protein NM_004380 with seq of 2443 aa from CREBBP gene>,
 <Protein NM_020197 with seq of 434 aa from SMYD2 gene>,
 <Protein NM_003642 with seq of 420 aa from HAT1 gene>,
 <Protein NM_030662 with seq of 401 aa from MAP2K2 gene>,
 <Protein NM_021078 with seq of 838 aa from KAT2A gene>,
 <Protein NM_000551 with seq of 214 aa from VHL gene>,
 <Protein NM_006709 with seq of 1211 aa from EHMT2 gene>,
 <Protein NM_001880 with seq of 506 aa from ATF2 gene>,
 <Protein NM_005923 with seq of 1375 aa from MAP3K5 gene>,
 <Protein NM_002613 with seq of 557 aa from PDPK1 gene>,
 <Protein NM_005204 with seq of 468 aa from MAP3K8 gene>,
 <Protein NM_004333 with seq of 767 aa from BRAF gene>,
 <Protein NM_001278549 with seq of 457 aa from PDK1 gene>,
 <Protein NM_030648 with seq of 367 aa from SETD7 gene>}
```