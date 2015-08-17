Builds a ["DROP ROLE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/drop_role.html).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.drop_role(:moderator)

statement.to_s
# => "DROP ROLE moderator;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### #if_exists

```ruby
statement = QueryBuilder::CQL.drop_role(:moderator).if_exists

statement.to_s
# => "DROP ROLE IF EXISTS moderator;"
```

## Operators

The statement doesn't use operators.
