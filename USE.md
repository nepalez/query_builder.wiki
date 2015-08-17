Builds a ["USE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#useStmt).

## Context

The statement can be built in the context of some **keyspace**.

```ruby
keyspace = QueryBuilder::CQL.keyspace(:wildlife)
```

## Basic Usage

```ruby
statement = keyspace.use

statement.to_s
# => "USE wildlife;"
```

## Modifiers (Clauses)

The statement doesn't support modifiers.

## Operators

The statement doesn't use operators.
