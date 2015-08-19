Builds a ["TRUNCATE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/truncate_r.html).

## Context

The statement can be built in a context of some **table**:

```ruby
table = QueryBuilder::CQL.keyspace(:wildlife).table(:species)
```

## Basic Usage

```ruby
statement = table.truncate

statement.to_s
# => "TRUNCATE species;"
```

## Modifiers (Clauses)

The statement doesn't supports modifiers

## Operators

The statement doesn't use operators.
