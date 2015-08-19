Builds an ["ALTER TABLE ... ADD" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/alter_table_r.html).

## Context

The statement(s) can be built in a context of some **column**:

```ruby
column = QueryBuilder::CQL.keyspace(:wildlife).table(:species).column(:weight)
```

## Basic Usage

```ruby
statement = column.create(:int)

statement.to_s
# => "ALTER TABLE wildlife.species ADD weight int;"
```

Use `:static` option to add static column:

```ruby
statement = column.create(:int, static: true)

statement.to_s
# => "ALTER TABLE wildlife.species ADD weight int STATIC;"
```

Use operators `cql_frozen` for adding frozen type (notice round brackets):

```ruby
statement = column.create(cql_frozen(:int))

statement.to_s
# => "ALTER TABLE wildlife.species ADD weight FROZEN <int>;"
```

Use operators `cql_list`, `cql_set`, `cql_map` for adding CQL collection type (notice round brackets):

```ruby
statement = column.create(cql_map(:int, :int))

statement.to_s
# => "ALTER TABLE wildlife.species ADD weight MAP<int, int>;"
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
* `cql_tuple`
