Builds a ["LIST ROLES" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/list_roles.html).

## Context

The statement can be built in a **root** context (`QueryBuilder::CQL`).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.roles

statement.to_s
# => "LIST ROLES;"
```

## Modifiers (Clauses)

The statement doesn't support modifiers.

## Operators

The statement doesn't use operators.
