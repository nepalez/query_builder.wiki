Builds a ["DROP TABLE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/drop_table_r.html).

## Context

The statement can be built in a context of some **table**:

```ruby
table = QueryBuilder::CQL.keyspace(:wildlife).table(:species)
```

## Basic Usage

```ruby
statement = table.drop

statement.to_s
# => "DROP TABLE wildlife.species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### if_exists

```ruby
statement = table.drop.if_exists

statement.to_s
# => "DROP TABLE IF EXISTS wildlife.species;"
```

## Operators

The statement doesn't use operators.
