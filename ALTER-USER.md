Builds an ["ALTER USER" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#alterUserStmt).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.alter_user(:andrew, :foobar)

statement.to_s
# => "ALTER USER andrew WITH PASSWORD 'foobar';"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `superuser(true|false)`

The modifiers can be applied many times at any order.

### #superuser

```ruby
statement = QueryBuilder::CQL.alter_user(:andrew, :foobar)
  .superuser

statement.to_s
# => "ALTER USER andrew WITH PASSWORD 'foobar' SUPERUSER;"
```

```ruby
statement = QueryBuilder::CQL.alter_user(:andrew, :foobar)
  .superuser(false)

statement.to_s
# => "ALTER USER andrew WITH PASSWORD 'foobar' NOSUPERUSER;"
```

## Operators

The statement doesn't use operators.
