Builds a ["BATCH" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/batch_r.html).

## Context

The statement can be build in the root context:

```ruby
root = QueryBuilder::CQL
```

## Basic Usage

```ruby
statement = root.batch
  .add(keyspaces(:wildlife).table(:species).delete(:areas))
  .add(keyspaces(:wildlife).table(:areas).insert(id: 1, name: :forest))

statement.to_s
# => "BEGIN BATCH DELETE areas FROM wildlife.species; INSERT INTO wildlife.areas (id, name) VALUES (1, 'forest'); APPLY BATCH;"
```

Using the `<<` method you can add as many queries to the batch as you need.

## Modifiers (Clauses)

The statement supports modifiers:
* `unlogged`
* `counter`
* `timestamp(value)`

### unlogged

```ruby
statement = root.batch.unlogged

statement.to_s
# => "BEGIN UNLOGGED BATCH; APPLY BATCH;"
```

### counter

```ruby
statement = root.batch.counter

statement.to_s
# => "BEGIN COUNTER BATCH; APPLY BATCH;"
```

### timestamp

```ruby
statement = root.batch.timestamp(100)

statement.to_s
# => "BEGIN BATCH USING TIMESTAMP 100; APPLY BATCH;"
```

## Operators

The statement doesn't use operators.
