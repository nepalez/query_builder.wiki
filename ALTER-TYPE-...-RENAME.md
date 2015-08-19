Builds an ["ALTER TYPE ... RENAME" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/cqlRefAlterType.html).

## Context

The statement(s) can be built in a context of some **type**:

```ruby
type = QueryBuilder::CQL.keyspace(:wildlife).type(:species)
```

## Basic Usage

```ruby
statement = type.rename(:weight, :body_weight)

statement.to_s
# => "ALTER TYPE wildlife.species RENAME weight TO body_weight;"
```

## Modifiers (Clauses)

The statement doesn't supports modifiers.

## Operators

The statement doesn't use operators.
