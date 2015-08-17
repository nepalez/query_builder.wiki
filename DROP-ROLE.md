Builds a ["DROP ROLE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/drop_role.html).

## Context

The statement can be built in a context of some **role**:

```ruby
role = QueryBuilder::CQL.role(:moderator)
```

## Basic Usage

```ruby
statement = role.drop

statement.to_s
# => "DROP ROLE moderator;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### #if_exists

```ruby
statement = role.drop.if_exists

statement.to_s
# => "DROP ROLE IF EXISTS moderator;"
```

## Operators

The statement doesn't use operators.
