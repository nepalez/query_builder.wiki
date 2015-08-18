Builds an ["ALTER TABLE ... WITH" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/alter_table_r.html).

See [ALTER TABLE](https://github.com/nepalez/query_builder/wiki/ALTER-TABLE) for queries that alters table columns.

## Context

The statement can be built in a context of some **table**:

```ruby
table = QueryBuilder::CQL.keyspace(:wildlife).table(:species)
```

## Basic Usage

```ruby
statement = table.alter(comment: "A most excellent and useful table")

statement.to_s
# => "ALTER TABLE wildlife.species WITH comment = 'A most excellent and useful table';"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `alter(options)`

The modifiers can be applied many times at any order.

### alter

The command adds new properties to the statement:

```ruby
statement = table
  .alter(comment: "A most excellent and useful table")
  .alter(read_repair_chance: 0.2, default_time_to_live: 0)

statement.to_s
# => "ALTER TABLE wildlife.species WITH comment = 'A most excellent and useful table' AND read_repair_chance = 0.2 AND default_time_to_live = 0;"
```

## Operators

The statement doesn't use operators.
