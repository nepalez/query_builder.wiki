Builds an ["ALTER KEYSPACE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/alter_keyspace_r.html).

## Context

The statement can be built in the context of some **keyspace**.

```ruby
keyspace = QueryBuilder::CQL.keyspace(:wildlife)
```

## Basic Usage

```ruby
statement = keyspace.alter

statement.to_s
# => "ALTER KEYSPACE wildlife;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `with(options)`

The modifiers can be applied many times at any order.

### with

```ruby
statement = keyspace.alter
  .with(replication: { class: :NetworkTopologyStrategy, DC1: 1, DC2: 3 })
  .with(durable_writes: false)

statement.to_s
# => "ALTER KEYSPACE wildlife WITH replication: {'class': 'NetworkTopologyStrategy', 'DC1': 1, 'DC2': 3} AND durable_writes: false;"
```

## Operators

The statement doesn't use operators.
