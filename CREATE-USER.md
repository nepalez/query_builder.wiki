Builds a ["CREATE USER" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#createUserStmt).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.create_user(:andrew, :foobar)

statement.to_s
# => "CREATE USER andrew WITH PASSWORD 'foobar';"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_not_exists`
* `superuser(true|false)`

The modifiers can be applied many times at any order.

### #if_not_exists

```ruby
statement = QueryBuilder::CQL.create_user(:andrew, :foobar)
  .if_not_exists

statement.to_s
# => "CREATE USER IF NOT EXISTS andrew WITH PASSWORD 'foobar';"
```

### #superuser

```ruby
statement = QueryBuilder::CQL.create_user(:andrew, :foobar)
  .superuser

statement.to_s
# => "CREATE USER andrew WITH PASSWORD 'foobar' SUPERUSER;"
```

```ruby
statement = QueryBuilder::CQL.create_user(:andrew, :foobar)
  .superuser(false)

statement.to_s
# => "CREATE USER andrew WITH PASSWORD 'foobar' NOSUPERUSER;"
```

## Operators

The statement doesn't use operators.
