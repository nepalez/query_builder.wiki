Builds a ["CREATE TYPE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#createTypeStmt).

## Context

The statement can be built in the context of some **type**.

```ruby
type = QueryBuilder::CQL.keyspace(:wildlife).type(:species)
```

## Basic Usage

```ruby
statement = type.create

statement.to_s
# => "CREATE TYPE wildlife.species ();"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_not_exists`
* `field(name, type)`

The modifiers can be applied many times at any order.

### #if_not_exists

```ruby
statement = type.create
  .if_not_exists

statement.to_s
# => "CREATE TYPE IF NOT EXISTS wildlife.species ();"
```

### #field

```ruby
statement = type.create
  .field(:name, cql_frozen[:text])
  .field(:number, :int)

statement.to_s
# => "CREATE TYPE wildlife.species (name FROZEN <text>, number int);"
```

Use operators:
* `cql_frozen[:type]` operator to make a type frozen (notice square brackets).
* `cql_map[:type, :type]`, `cql_set[:type]`, and `cql_list[:type]` for CQL collection types.

```ruby
statement = type.create
  .field(:name, :text)
  .field(:families, cql_set[:text])

statement.to_s
# => "CREATE TYPE wildlife.species (name text, families SET<text>);"
```

## Operators

The statement uses operators in the `field` type definition:
* `cql_frozen`
* `cql_list`
* `cql_set`
* `cql_map`
