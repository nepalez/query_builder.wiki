Creates the AST for the ["CREATE USER" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#createUserStmt).

## Basic Usage

```ruby
statement = CQLBuilder.create_user(:andrew)

statement.to_s
# => "CREATE USER \"andrew\";"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_not_exists`
* `with_password(password)`
* `superuser(true|false)`

The modifiers can be applied many times at any order.

### if_not_exists

```ruby
statement = CQLBuilder.create_user(:andrew).if_not_exists

statement.to_s
# => "CREATE USER IF NOT EXISTS \"andrew\";"
```

### with_password

```ruby
statement = CQLBuilder.create_user(:andrew).with_password(:foo)

statement.to_s
# => "CREATE USER \"andrew\" WITH PASSWORD 'foo';"
```

### superuser

```ruby
statement = CQLBuilder.create_user(:andrew).superuser

statement.to_s
# => "CREATE USER \"andrew\" SUPERUSER;"
```

```ruby
statement = CQLBuilder.create_user(:andrew).superuser(false)

statement.to_s
# => "CREATE USER \"andrew\" NOSUPERUSER;"
```

## Operators

The statement doesn't use operators.
