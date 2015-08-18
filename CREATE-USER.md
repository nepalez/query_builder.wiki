Builds a ["CREATE USER" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/create_user_r.html).

## Context

The statement can be built in the context of some **user**.

```ruby
user = QueryBuilder::CQL.user(:andrew)
```

## Basic Usage

```ruby
statement = user.create(:foobar)

statement.to_s
# => "CREATE USER andrew WITH PASSWORD 'foobar';"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_not_exists`
* `superuser(true|false)`

The modifiers can be applied many times at any order.

### if_not_exists

```ruby
statement = user.create(:foobar)
  .if_not_exists

statement.to_s
# => "CREATE USER IF NOT EXISTS andrew WITH PASSWORD 'foobar';"
```

### superuser

```ruby
statement = user.create(:foobar)
  .superuser

statement.to_s
# => "CREATE USER andrew WITH PASSWORD 'foobar' SUPERUSER;"
```

```ruby
statement = user.create(:foobar)
  .superuser(false)

statement.to_s
# => "CREATE USER andrew WITH PASSWORD 'foobar' NOSUPERUSER;"
```

## Operators

The statement doesn't use operators.
