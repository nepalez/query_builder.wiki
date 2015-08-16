Builds a ["LIST USERS" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#listUsersStmt).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.list_users

statement.to_s
# => "LIST USERS;"
```

## Modifiers (Clauses)

The statement doesn't support modifiers.

## Operators

The statement doesn't use operators.
