Builds a ["DROP AGGREGATE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/drop_UDA.html).

## Context

The statement can be built in the context of some **aggregate**.

```ruby
aggregate = QueryBuilder::CQL.keyspace(:wildlife).aggregate(:numAverage)
```

## Basic Usage

```ruby
statement = aggregate.drop

statement.to_s
# => "DROP AGGREGATE wildlife.numAverage;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### #if_exists

```ruby
statement = aggregate.drop.if_exists

statement.to_s
# => "DROP AGGREGATE IF EXISTS wildlife.numAverage;"
```

## Operators

The statement doesn't use operators.
