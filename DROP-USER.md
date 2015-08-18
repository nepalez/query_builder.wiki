Builds a ["DROP USER" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/drop_user_r.html).

## Context

The statement can be built in a context of some **user**:

```ruby
user = QueryBuilder::CQL.user(:andrew)
```

## Basic Usage

```ruby
statement = user.drop

statement.to_s
# => "DROP USER andrew;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### if_exists

```ruby
statement = user.drop.if_exists

statement.to_s
# => "DROP USER IF EXISTS andrew;"
```

## Operators

The statement doesn't use operators.
