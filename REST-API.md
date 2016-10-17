## Introduction

In this database, the REST API uses HTTP queries to retrieve all meaningful biological information. Queries to most of the endpoints can be refined by adding *filters*, which are often shared among many endpoints - it makes the system easier to learn and use, as the same syntax is always valid across different endpoints.

The output format is JSON.

## Filters

You can specify one or more filters by appending 'filters' query string to any of endpoints. Remember to start from question mark and add equality sign after word 'filters'. It should look like:
```shell
/chosen-endpoint/argument_1?filters=your_filters
```

### A single filter
You should specify three things in each filter:
1. A target (an accessor; which property from which model should be taken into account)
2. A comparator (how should the value of specified target be compared to the value specified by you)
3. A value (which values of target you want to include/exclude, use to compare)

The three elements are separated with colons, so a single filter should be like:
```shell
/chosen-endpoint/argument_1?filters=Mutation.sources:in:1KGenomes
```

### Multiple filters

Combining filters means that both filters should be satisfied for given entity ("and" joining).

```shell
/chosen-endpoint/argument_1?filters=Mutation.sources:in:1KGenomes;Mutation.populations_1KG:is:East Asian,African;
```

As shown above, combining multiple values is also possible, with `,` (comma).

### Comparators

TBD

## GET Endpoints

### Protein-specific

#### Single mutation

Required attributes:
* refseq: NM_000123
* mutation_identified: A12R

TBD

#### All mutations in gene

Required attributes:
* refseq: NM_000123
```shell
https://rl-db.oicr.on.ca/protein/mutations/NM_000123
```

Example:
Get all mutations in gene `NM_000123` and from dataset `ESP6500`
```shell
https://rl-db.oicr.on.ca/protein/mutations/NM_000123?filters=Mutation.sources:in:ESP6500
```

### Network

TBD

### Genomic

#### Single DNA mutation

Required attributes:
* chromosome: chr1
* position: 123456
* minor_allele: T

Optional attributes:
* major_allele: A (specifying verifies correctness)  

TBD

#### All mutations in range of DNA coordinates

Required attributes:
* chromosome: chr1
* start: 123456
* end: 223456

TBD