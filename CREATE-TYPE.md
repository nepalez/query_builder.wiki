Builds a ["CREATE TYPE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/cqlRefcreateType.html).

## Context

The statement can be built in the context of some **type**.

```ruby
type = QueryBuilder::CQL.keyspace(:wildlife).type(:species)
```

## Basic Usage

```ruby
statement = type.create(id: :int, name: :text)

statement.to_s
# => "CREATE TYPE wildlife.species (id int, type text);"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `add(options)`
* `if_not_exists`

The modifiers can be applied many times at any order.

### add

Adds new fields to the type:

```ruby
statement = type
  .create(name: cql_frozen[:text])
  .add(number: :int)

statement.to_s
# => "CREATE TYPE wildlife.species (name FROZEN <text>, number int);"
```

Use operators:
* `cql_frozen[:type]` operator to make a type frozen (notice square brackets).
* `cql_map[:type, :type]`, `cql_set[:type]`, and `cql_list[:type]` for CQL collection types.

```ruby
statement = type
  .create(name: :text)
  .add(families: cql_set[:text])

statement.to_s
# => "CREATE TYPE wildlife.species (name text, families SET<text>);"
```

### if_not_exists

```ruby
statement = type.create(id: :int, type: :text)
  .if_not_exists

statement.to_s
# => "CREATE TYPE IF NOT EXISTS wildlife.species (id int, type text);"
```

## Operators

The statement uses operators in the `add` type definition:
* `cql_frozen`
* `cql_list`
* `cql_set`
* `cql_map`
