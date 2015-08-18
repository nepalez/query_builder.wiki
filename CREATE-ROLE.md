Builds a ["CREATE USER" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#createUserStmt).

## Context

The statement can be built in the context of some **role**.

```ruby
user = QueryBuilder::CQL.role(:admin)
```

## Basic Usage

```ruby
statement = user.create

statement.to_s
# => "CREATE ROLE admin;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_not_exists`
* `with(options)`

The modifiers can be applied many times at any order.

### if_not_exists

```ruby
statement = user.create
  .if_not_exists

statement.to_s
# => "CREATE ROLE IF NOT EXISTS admin;"
```

### with

```ruby
statement = user.create
  .with(password: :foobar)
  .with(login: true, superuser: true)

statement.to_s
# => "CREATE ROLE admin WITH password = 'foobar' AND login = true AND superuser = true;"
```

## Operators

The statement doesn't use operators.
