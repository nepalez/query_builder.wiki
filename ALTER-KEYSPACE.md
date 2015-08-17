Builds an ["ALTER KEYSPACE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#alterKeyspaceStmt).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.alter_keyspace(:wwf)

statement.to_s
# => "ALTER KEYSPACE wwf;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `with(options)`

The modifiers can be applied many times at any order.

### with

```ruby
statement = QueryBuilder::CQL
  .alter_keyspace(:wwf)
  .with(replication: { class: :NetworkTopologyStrategy, DC1: 1, DC2: 3 })
  .with(durable_writes: false)

statement.to_s
# => "ALTER KEYSPACE wwf WITH replication: {'class': 'NetworkTopologyStrategy', 'DC1': 1, 'DC2': 3} AND durable_writes: false;"
```

## Operators

The statement doesn't use operators.
