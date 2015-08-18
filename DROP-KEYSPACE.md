Builds a ["DROP KEYSPACE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/drop_keyspace_r.html).

## Context

The statement can be built in the context of some **keyspace**.

```ruby
keyspace = QueryBuilder::CQL.keyspace(:wildlife)
```

## Basic Usage

```ruby
statement = keyspace.drop

statement.to_s
# => "DROP KEYSPACE wildlife;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### if_exists

```ruby
statement = keyspace.drop.if_exists

statement.to_s
# => "DROP KEYSPACE IF EXISTS wildlife;"
```

## Operators

The statement doesn't use operators.
