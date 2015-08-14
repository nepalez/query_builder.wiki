Creates the AST for the ["TRUNCATE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#truncateStmt).

## Basic Usage

```ruby
statement = CQLBuilder.truncate(:my_table)

statement.to_s
# => "TRUNCATE \"my_table\";"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `use(:my_keyspace)`

### use

```ruby
statement = CQLBuilder.truncate(:my_table).use(:my_keyspace)

statement.to_s
# => "TRUNCATE \"my_keyspace\".\"my_table\";"
```

## Operators

The statement doesn't use operators.
