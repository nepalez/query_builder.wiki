Creates the AST for the ["DROP USER" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#dropUserStmt).

## Basic Usage

```ruby
statement = CQLBuilder.drop_user(:andrew)

statement.to_s
# => "DROP USER andrew;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### #if_exists

```ruby
statement = CQLBuilder.drop_user(:andrew).if_exists

statement.to_s
# => "DROP USER IF EXISTS andrew;"
```

## Operators

The statement doesn't use operators.
