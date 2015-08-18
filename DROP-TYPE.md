Builds a ["DROP TYPE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/cqlRefDropType.html).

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

### if_exists

```ruby
statement = type.drop.if_exists

statement.to_s
# => "DROP TYPE IF EXISTS wildlife.species;"
```

## Operators

The statement doesn't use operators.
