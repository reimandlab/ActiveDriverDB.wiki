## Introduction

In this database, the REST API uses HTTP queries to retrieve all meaningful biological information. Queries to most of the endpoints can be refined by adding *filters*, which are often shared among many endpoints - it makes the system easier to learn and use, as the same syntax is always valid across different endpoints.

The output format is JSON.

## Filters

You can specify one or more filters by appending 'filters' query string to any of endpoints. Remember to start from question mark and add equality sign after word 'filters'. It should look like:
```shell
/chosen-endpoint/argument_1?filters=your_filters
```

### A single filter
You should specify three things for each filter:

1. A target (an accessor; which property from which model should be taken into account)
2. A comparator (how the value of given target should be compared to the value that you will specify)
3. A value (which values of target you want to include/exclude, use to compare)

The three elements are separated with colons, so a single filter should be like:
```shell
/an-endpoint/arg_1?filters=Mutation.sources:in:1KGenomes
```

### Multiple filters

Combining filters means that both filters should be satisfied for given entity ("and" joining).

To combine filters, separate them with semicolons:

```shell
/an-endpoint/arg_1?filters=Mutation.sources:in:1KGenomes;Mutation.populations_1KG:in:African
```

### Multiple values

You can add more than one value (separated with commas) if it is sensible for given comparator. For example you can write:

```shell
/an-endpoint/arg_1?filters=Mutation.sources:in:1KGenomes;Mutation.populations_1KG:in:East Asian,African
```

### Comparators

There is a number of comparators available. Often filters restrict use of comparators to specified subset which are called "allowed comparators". It's often the case for values or targets that are list-based - then only operators like 'in' or 'ni' are sensible.

Following comparators might be used:
* `ge`: is x greater or equal to y?
* `le`: is x lower or equal to y?
* `gt`: is x greater than y?
* `lt`: is x lower than y?
* `eq`: is x equal to y?
* `in`: does x contain y?
* `ni`: does y contain x?

## GET Endpoints

### Protein-specific

Mutations returned by following endpoints are _known_ that is they are in one of ours datasets. By default you will get results (or 404 if nothing was found) for 'Cancer' (TCGA) dataset. To change dataset, use filters. If you are getting empty response (404 or '[]'), then given mutation is not in the active dataset.

#### Single mutation

Required attributes:
* refseq: NM_000123
* mutation_position: 77
* mutated_residue: L (alternative) amino acid

Syntax:

```shell
/protein/mutation/<refseq>/<mutation_position>/<mutated_residue>
```

Example:

```shell
https://activedriverdb.org/protein/mutation/NM_000546/76/L
https://activedriverdb.org/protein/mutation/NM_000546/77/L
```

#### All known mutations in given isoform sequence

Required attributes:
* refseq: NM_000123

Syntax:

```shell
/protein/known_mutations/<refseq>
```

Example:

```shell
https://activedriverdb.org/protein/known_mutations/NM_000123
```

Example:
Get all mutations in gene `NM_000123` and from dataset `ESP6500`
```shell
https://activedriverdb.org/protein/known_mutations/NM_000123?filters=Mutation.sources:in:ESP6500
```

### Network

TBD

### Genomic

#### Single DNA mutation

Required attributes:
* chromosome: chr1
* position: 123456
* major_allele: A
* minor_allele: T

Syntax:

```shell
/chromosome/mutation/<chromosome>/<position>/<major_allele>/<minor_allele>
```

Example:

```shell
https://activedriverdb.org/chromosome/mutation/chr12/57490358/C/A
```

#### All mutations in range of DNA coordinates

Required attributes:
* chromosome: chr1
* start: 123456
* end: 223456

TBD

## Troubleshooting

If you got following message:
```
This site can’t be reached
activedriverdb.org refused to connect.
```
check if your URL starts with `https://`, not `http://`