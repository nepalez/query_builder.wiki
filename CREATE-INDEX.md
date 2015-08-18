Builds a ["CREATE INDEX" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/create_index_r.html).

## Context

The statement can be built in a context of some **index**:

```ruby
index = QueryBuilder::CQL
  .keyspace(:wildlife)
  .table(:species)
  .index(:species_state)
```

## Basic Usage

```ruby
statement = index.create(:id, :priority)

statement.to_s
# => "CREATE INDEX species_state ON wildlife.species (id, priority);"
```

A custom index is created when index has **no name**:

```ruby
statement = QueryBuilder::CQL.keyspace(:wildlife).table(:species)
  .index
  .create(:id, :priority)

statement.to_s
# => "CREATE CUSTOM INDEX ON species (id, priority);"
```

## Modifiers (Clauses)

The statement supports modifiers:
* [add](#add)
* [if_not_exists](#if_not_exists)
* [using](#using)
* [with](#with)

The modifiers can be applied many times at any order.

### add

Adds additional columns to the index

```ruby
statement = index.create(:id)
  .add(:priority, :state)

statement.to_s
# => "CREATE INDEX species_state ON wildlife.species (id, priority, state);"
```

Use an array for the composite partition key `(id, priority)`:

```ruby
statement = index.create([:id, :priority], :state)

statement.to_s
# => "CREATE INDEX species_state ON wildlife.species ((id, priority), state);"
```

Use `cql_keys` operator to provide index on map collection keys (notice square brackets):

```ruby
statement = index.create(cql_keys[:state])

statement.to_s
# => "CREATE INDEX species_state ON wildlife.species (KEYS(state));"
```

Use `cql_entries` operator to provide index on map entries (notice square brackets):

```ruby
statement = index.create(cql_entries[:state])

statement.to_s
# => "CREATE INDEX species_state ON wildlife.species (ENTRIES(state));"
```

Use `cql_full` operator to provide index on a full frozen collection (notice square brackets):

```ruby
statement = index.create(cql_full[:state])

statement.to_s
# => "CREATE INDEX species_state ON wildlife.species (FULL(state));"
```

### if_not_exists

```ruby
statement = index.create(:id, :priority)
  .if_not_exists

statement.to_s
# => "CREATE INDEX IF NOT EXISTS species_state ON wildlife.species (id, priority);"
```

### using

```ruby
statement = index.create(:id, :priority)
  .using("path.to.the.IndexClass")

statement.to_s
# => "CREATE INDEX species_state ON wildlife.species (id, priority) USING 'path.to.the.IndexClass';"
```

### with

```ruby
statement = index.create(:id, :priority)
  .with(storage: "/mnt/ssd/indexes/")

statement.to_s
# => "CREATE INDEX species_state ON wildlife.species (id, priority) WITH OPTIONS = {'storage': '/mnt/ssd/indexes/'};"
```

## Operators

The statement uses operators to provide collection keys in `add` statement:
* `cql_keys`
* `cql_entries`
* `cql_full`
