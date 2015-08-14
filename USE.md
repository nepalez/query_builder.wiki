Creates the AST for the ["USE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#useStmt).

## Basic Usage

```ruby
statement = CQLBuilder.use(:my_keyspace)

statement.to_s
# => "USE \"my_keyspace\";"
```

## Modifiers (Clauses)

The statement doesn't support modifiers.

## Operators

The statement doesn't use operators.
