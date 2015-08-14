Creates the AST for the ["DROP KEYSPACE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#dropKeyspaceStmt).

## Basic Usage

```ruby
statement = CQLBuilder.drop_keyspace(:my_keyspace)

statement.to_s
# => "DROP KEYSPACE \"my_keyspace\";"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### if_exists

```ruby
statement = CQLBuilder.drop_keyspace(:my_keyspace).if_exists

statement.to_s
# => "DROP KEYSPACE IF EXISTS \"my_keyspace\";"
```

## Operators

The statement doesn't use operators.
