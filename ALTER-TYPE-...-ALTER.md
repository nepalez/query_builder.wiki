Builds an ["ALTER TYPE ... ALTER" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/cqlRefAlterType.html).

## Context

The statement(s) can be built in a context of some **field**:

```ruby
field = QueryBuilder::CQL.keyspace(:wildlife).type(:species).field(:weight)
```

## Basic Usage

```ruby
statement = field.alter(:int)

statement.to_s
# => "ALTER TYPE wildlife.species ALTER weight TYPE int;"
```

Use operators `cql_frozen` for setting frozen type (notice round brackets):

```ruby
statement = field.alter(cql_frozen(:int))

statement.to_s
# => "ALTER TYPE wildlife.species ALTER weight TYPE FROZEN <int>;"
```

Use operators `cql_list`, `cql_set`, `cql_map` for setting CQL collection type (notice round brackets):

```ruby
statement = field.alter(cql_map(:int, :int))

statement.to_s
# => "ALTER TYPE wildlife.species ALTER weight TYPE MAP<int, int>;"
```

## Modifiers (Clauses)

The statement doesn't supports modifiers.

## Operators

The statement uses operators:
* `cql_frozen`
* `cql_list`
* `cql_set`
* `cql_map`
* `cql_tuple`
