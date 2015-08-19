Builds an ["ALTER TABLE ... ALTER" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/alter_table_r.html).

## Context

The statement(s) can be built in a context of some **column**:

```ruby
column = QueryBuilder::CQL.keyspace(:wildlife).table(:species).column(:weight)
```

## Basic Usage

```ruby
statement = column.alter(:int)

statement.to_s
# => "ALTER TABLE wildlife.species ALTER weight TYPE int;"
```

Use operators `cql_frozen` for setting frozen type (notice round brackets):

```ruby
statement = column.alter(cql_frozen(:int))

statement.to_s
# => "ALTER TABLE wildlife.species ALTER weight TYPE FROZEN <int>;"
```

Use operators `cql_list`, `cql_set`, `cql_map` for setting CQL collection type (notice round brackets):

```ruby
statement = column.alter(cql_map(:int, :int))

statement.to_s
# => "ALTER TABLE wildlife.species ALTER weight TYPE MAP<int, int>;"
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
