Builds a ["GRANT" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/grant_r.html).

## Context

The statement can be built in a context of some **permission**.

A permission can be defined for the root (ALL KEYSPACES):

```ruby
permission = QueryBuilder::CQL.permission(:drop)
```

or for a specific keyspace:

```ruby
permission = QueryBuilder::CQL.keyspace(:wildlife).permission(:create)
```

or for a specific table:

```ruby
permission = QueryBuilder::CQL
  .keyspace(:wildlife)
  .table(:species)
  .permission(:alter)
```

When the permission is defined without name, it corresponds to ALL PERMISSIONS.

## Basic Usage

The statement is built depending from the context and name of the permission. The argument of `grant_to` can be the name of user, or role:

```ruby
statement = QueryBuilder::CQL.permission.grant_to(:admin)

statement.to_s
# => "GRANT ALL PERMISSIONS ON ALL KEYSPACES TO admin;"
```

For the specific permission:

```ruby
statement = QueryBuilder::CQL.permission(:create).grant_to(:andrew)

statement.to_s
# => "GRANT CREATE PERMISSION ON ALL KEYSPACES TO andrew;"
```

For the specific keyspace:

```ruby
statement = QueryBuilder::CQL
  .keyspace(:wildlife)
  .permission(:select)
  .grant_to(:user)

statement.to_s
# => "GRANT SELECT PERMISSION ON KEYSPACE wildlife TO user;"
```

For the specific table:

```ruby
statement = QueryBuilder::CQL
  .keyspace(:wildlife)
  .table(:species)
  .permission(:modify)
  .grant_to(:moderator)

statement.to_s
# => "GRANT MODIFY PERMISSION ON TABLE wildlife.species TO moderator;"
```

## Modifiers (Clauses)

The statement doesn't support modifiers.

## Operators

The statement doesn't use operators.
