Creates the AST for the ["DROP KEYSPACE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#dropKeyspaceStmt).

## Basic Usage

```ruby
statement = CQLBuilder.drop_keyspace(:wwf)

statement.to_s
# => "DROP KEYSPACE wwf;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### #if_exists

```ruby
statement = CQLBuilder.drop_keyspace(:wwf).if_exists

statement.to_s
# => "DROP KEYSPACE IF EXISTS wwf;"
```

## Operators

The statement doesn't use operators.
