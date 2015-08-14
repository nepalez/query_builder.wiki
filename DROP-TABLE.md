Creates the AST for the ["DROP TABLE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#dropTableStmt).

## Basic Usage

```ruby
statement = CQLBuilder.drop_table(:my_table)

statement.to_s
# => "DROP KEYSPACE \"my_table\";"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `use(:my_keyspace)`
* `if_exists`

### if_exists

```ruby
statement = CQLBuilder.drop_table(:my_table).if_exists

statement.to_s
# => "DROP TABLE IF EXISTS \"my_table\";"
```

### use

```ruby
statement = CQLBuilder.drop_table(:my_table).use(:my_keyspace)

statement.to_s
# => "DROP TABLE IF EXISTS \"my_keyspace\".\"my_table\";"
```

## Operators

The statement doesn't use operators.
