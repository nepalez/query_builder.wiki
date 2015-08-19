Builds a ["LIST PERMISSIONS" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/list_permissions_r.html).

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

The statement is built depending on context and name of the permission. The argument of `of` can be the name of user, or role:

```ruby
statement = QueryBuilder::CQL.permission.of(:admin)

statement.to_s
# => "LIST ALL PERMISSIONS ON ALL KEYSPACES OF admin;"
```

For the specific permission:

```ruby
statement = QueryBuilder::CQL.permission(:create).of(:andrew)

statement.to_s
# => "LIST CREATE PERMISSION ON ALL KEYSPACES OF andrew;"
```

For the specific keyspace:

```ruby
statement = QueryBuilder::CQL
  .keyspace(:wildlife)
  .permission(:select)
  .of(:user)

statement.to_s
# => "LIST SELECT PERMISSION ON KEYSPACE wildlife OF user;"
```

For the specific table:

```ruby
statement = QueryBuilder::CQL
  .keyspace(:wildlife)
  .table(:species)
  .permission(:modify)
  .of(:moderator)

statement.to_s
# => "LIST MODIFY PERMISSION ON TABLE wildlife.species OF moderator;"
```

## Modifiers (Clauses)

The statement support modifiers:
* norecursive

### norecursive

```ruby
statement = QueryBuilder::CQL
  .keyspace(:wildlife)
  .table(:species)
  .permission(:modify)
  .of(:moderator)
  .norecursive

statement.to_s
# => "LIST MODIFY PERMISSION ON TABLE wildlife.species OF moderator NORECURSIVE;"
```

## Operators

The statement doesn't use operators.
