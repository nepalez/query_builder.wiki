Builds an ["ALTER TABLE ... RENAME" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/alter_table_r.html).

## Context

The statement(s) can be built in a context of some **column**:

```ruby
column = QueryBuilder::CQL.keyspace(:wildlife).table(:species).column(:weight)
```

## Basic Usage

```ruby
statement = column.rename(:body_weight)

statement.to_s
# => "ALTER TABLE wildlife.species RENAME weight TO body_weight;"
```

## Modifiers (Clauses)

The statement doesn't supports modifiers.

## Operators

The statement doesn't use operators.
