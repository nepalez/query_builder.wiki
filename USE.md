Builds a ["USE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/use_r.html).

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
