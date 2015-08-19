Builds an ["ALTER TYPE ... ADD" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/cqlRefAlterType.html).

## Context

The statement(s) can be built in a context of some **type**:

```ruby
type = QueryBuilder::CQL.keyspace(:wildlife).type(:species)
```

## Basic Usage

```ruby
statement = type.add(:weight, :int)

statement.to_s
# => "ALTER TYPE wildlife.species ADD weight int;"
```

Use operators `cql_frozen` for adding frozen type (notice round brackets):

```ruby
statement = type.add(:weight, cql_frozen(:int))

statement.to_s
# => "ALTER TYPE wildlife.species ADD weight FROZEN <int>;"
```

Use operators `cql_list`, `cql_set`, `cql_map` for adding CQL collection type (notice round brackets):

```ruby
statement = type.add(:weight, cql_map(:int, :int))

statement.to_s
# => "ALTER TYPE wildlife.species ADD weight MAP<int, int>;"
```

## Modifiers (Clauses)

The statement doesn't supports modifiers.

## Modifiers (Clauses)

The statement doesn't supports modifiers.

## Operators

The statement uses operators:
* `cql_frozen`
* `cql_list`
* `cql_set`
* `cql_map`
