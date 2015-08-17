Builds a ["DROP FUNCTION" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/drop_function.html).

## Context

The statement can be built in the context of some **function**.

```ruby
function = QueryBuilder::CQL.keyspace(:wildlife).function(:count_species)
```

## Basic Usage

```ruby
statement = function.drop

statement.to_s
# => "DROP FUNCTION wildlife.count_species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### #if_exists

```ruby
statement = function.drop.if_exists

statement.to_s
# => "DROP FUNCTION IF EXISTS wildlife.count_species;"
```

## Operators

The statement doesn't use operators.
