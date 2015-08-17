Builds a ["CREATE KEYSPACE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#createKeyspaceStmt).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.create_keyspace(:wwf)

statement.to_s
# => "CREATE KEYSPACE wwf;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_not_exists`
* `with(options)`

The modifiers can be applied many times at any order.

### #if_not_exists

```ruby
statement = QueryBuilder::CQL.create_keyspace(:wwf).if_not_exists

statement.to_s
# => "CREATE KEYSPACE IF NOT EXISTS wwf;"
```

### #with

```ruby
statement = QueryBuilder::CQL
  .create_keyspace(:wwf)
  .with(replication: { class: :NetworkTopologyStrategy, DC1: 1, DC2: 3 })
  .with(durable_writes: false)

statement.to_s
# => "CREATE KEYSPACE wwf WITH replication: {'class': 'NetworkTopologyStrategy', 'DC1': 1, 'DC2': 3} AND durable_writes: false;"
```

## Operators

The statement doesn't use operators.
