Builds a ["DROP USER" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#dropUserStmt).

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

### #if_exists

```ruby
statement = user.drop.if_exists

statement.to_s
# => "DROP USER IF EXISTS andrew;"
```

## Operators

The statement doesn't use operators.
