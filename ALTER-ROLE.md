Builds an ["ALTER ROLE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/alter_role.html).

## Context

The statement can be built in a context of some **role**:

```ruby
role = QueryBuilder::CQL.role(:admin)
```

## Basic Usage

```ruby
statement = role.alter(:foobar)

statement.to_s
# => "ALTER ROLE admin WITH PASSWORD 'foobar';"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `password(string)`
* `superuser(true|false)`

The modifiers can be applied many times at any order.

### password

Redefines the password:

```ruby
statement = role.alter(:foobar)
  .password(:bazqux)

statement.to_s
# => "ALTER ROLE admin WITH PASSWORD 'bazqux';"
```

### superuser

```ruby
statement = role.alter(:foobar)
  .superuser

statement.to_s
# => "ALTER ROLE admin WITH PASSWORD 'foobar' SUPERUSER;"
```

```ruby
statement = role.alter(:foobar)
  .superuser(false)

statement.to_s
# => "ALTER ROLE admin WITH PASSWORD 'foobar' NOSUPERUSER;"
```

## Operators

The statement doesn't use operators.
