Builds a ["DROP KEYSPACE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#dropKeyspaceStmt).

## Context

The statement can be built in the context of some **keyspace**.

```ruby
keyspace = QueryBuilder::CQL.keyspace(:wildlife)
```

## Basic Usage

```ruby
statement = keyspace.drop

statement.to_s
# => "DROP KEYSPACE wildlife;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### #if_exists

```ruby
statement = keyspace.drop.if_exists

statement.to_s
# => "DROP KEYSPACE IF EXISTS wildlife;"
```

## Operators

The statement doesn't use operators.
