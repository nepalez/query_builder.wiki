Builds an ["ALTER USER" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/alter_user_r.html).

## Context

The statement can be built in a context of some **user**:

```ruby
user = QueryBuilder::CQL.user(:andrew)
```

## Basic Usage

```ruby
statement = user.alter(:foobar)

statement.to_s
# => "ALTER USER andrew WITH PASSWORD 'foobar';"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `password(string)`
* `superuser(true|false)`

The modifiers can be applied many times at any order.

### password

Redefines the password:

```ruby
statement = user.alter(:foobar)
  .password(:bazqux)

statement.to_s
# => "ALTER USER andrew WITH PASSWORD 'bazqux';"
```

### superuser

```ruby
statement = user.alter(:foobar)
  .superuser

statement.to_s
# => "ALTER USER andrew WITH PASSWORD 'foobar' SUPERUSER;"
```

```ruby
statement = user.alter(:foobar)
  .superuser(false)

statement.to_s
# => "ALTER USER andrew WITH PASSWORD 'foobar' NOSUPERUSER;"
```

## Operators

The statement doesn't use operators.
