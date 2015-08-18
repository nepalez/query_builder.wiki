Builds a ["REVOKE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/revoke_r.html).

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

The statement is built depending from the context and name of the permission. The argument of `revoke_from` can be the name of user, or role:

```ruby
statement = QueryBuilder::CQL.permission.revoke_from(:admin)

statement.to_s
# => "REVOKE ALL PERMISSIONS ON ALL KEYSPACES FROM admin;"
```

For the specific permission:

```ruby
statement = QueryBuilder::CQL.permission(:create).revoke_from(:andrew)

statement.to_s
# => "REVOKE CREATE PERMISSION ON ALL KEYSPACES FROM andrew;"
```

For the specific keyspace:

```ruby
statement = QueryBuilder::CQL
  .keyspace(:wildlife)
  .permission(:select)
  .revoke_from(:user)

statement.to_s
# => "REVOKE SELECT PERMISSION ON KEYSPACE wildlife FROM user;"
```

For the specific table:

```ruby
statement = QueryBuilder::CQL
  .keyspace(:wildlife)
  .table(:species)
  .permission(:modify)
  .revoke_from(:moderator)

statement.to_s
# => "REVOKE MODIFY PERMISSION ON TABLE wildlife.species FROM moderator;"
```

## Modifiers (Clauses)

The statement doesn't support modifiers.

## Operators

The statement doesn't use operators.
