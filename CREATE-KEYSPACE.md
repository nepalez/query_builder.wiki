Builds a ["CREATE KEYSPACE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/create_keyspace_r.html).

## Context

The statement can be built in the context of some **keyspace**.

```ruby
keyspace = QueryBuilder::CQL.keyspace(:wildlife)
```

## Basic Usage

```ruby
statement = keyspace.create

statement.to_s
# => "CREATE KEYSPACE wildlife;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_not_exists`
* `with(options)`

The modifiers can be applied many times at any order.

### if_not_exists

```ruby
statement = keyspace.create
  .if_not_exists

statement.to_s
# => "CREATE KEYSPACE IF NOT EXISTS wildlife;"
```

### with

```ruby
statement = keyspace.create
  .with(replication: { class: :NetworkTopologyStrategy, DC1: 1, DC2: 3 })
  .with(durable_writes: false)

statement.to_s
# => "CREATE KEYSPACE wildlife WITH replication: {'class': 'NetworkTopologyStrategy', 'DC1': 1, 'DC2': 3} AND durable_writes: false;"
```

## Operators

The statement doesn't use operators.
