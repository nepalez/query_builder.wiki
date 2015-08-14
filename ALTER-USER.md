Creates the AST for the ["ALTER USER" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#alterUserStmt).

## Basic Usage

```ruby
statement = CQLBuilder.alter_user(:andrew)

statement.to_s
# => "ALTER USER \"andrew\";"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `with_password(password)`
* `superuser(true|false)`

The modifiers can be applied many times at any order.

### with_password

```ruby
statement = CQLBuilder.alter_user(:andrew).with_password(:foo)

statement.to_s
# => "ALTER USER \"andrew\" WITH PASSWORD 'foo';"
```

### superuser

```ruby
statement = CQLBuilder.alter_user(:andrew).superuser

statement.to_s
# => "ALTER USER \"andrew\" SUPERUSER;"
```

```ruby
statement = CQLBuilder.alter_user(:andrew).superuser(false)

statement.to_s
# => "ALTER USER \"andrew\" NOSUPERUSER;"
```

## Operators

The statement doesn't use operators.
