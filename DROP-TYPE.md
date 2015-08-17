Builds a ["DROP TYPE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#dropTypeStmt).

## Context

The statement can be built in the context of some **type**.

```ruby
type = QueryBuilder::CQL.keyspace(:wildlife).type(:species)
```

## Basic Usage

```ruby
statement = type.drop

statement.to_s
# => "DROP TYPE wildlife.species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### #if_exists

```ruby
statement = type.drop.if_exists

statement.to_s
# => "DROP TYPE IF EXISTS wildlife.species;"
```

## Operators

The statement doesn't use operators.
