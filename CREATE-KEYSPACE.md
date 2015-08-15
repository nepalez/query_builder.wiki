Creates the AST for the ["CREATE KEYSPACE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#createKeyspaceStmt).

## Basic Usage

```ruby
statement = CQLBuilder.create_keyspace(:wtf)

statement.to_s
# => "CREATE KEYSPACE wtf;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_not_exists`
* `with(hash)`

The modifiers can be applied many times at any order.

### #if_not_exists

```ruby
statement = CQLBuilder.create_keyspace(:wtf).if_not_exists

statement.to_s
# => "CREATE KEYSPACE IF NOT EXISTS wtf;"
```

### #with

```ruby
statement = CQLBuilder
  .create_keyspace(:wtf)
  .with(replication: { class: :NetworkTopologyStrategy, DC1: 1, DC2: 3 })
  .with(durable_writes: false)

statement.to_s
# => "CREATE KEYSPACE wtf WITH replication: {'class': 'NetworkTopologyStrategy', 'DC1': 1, 'DC2': 3} AND durable_writes: false;"
```

## Operators

The statement doesn't use operators.
