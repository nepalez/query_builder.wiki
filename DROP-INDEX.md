Builds a ["DROP INDEX" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/drop_index_r.html).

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
statement = index.drop

statement.to_s
# => "DROP INDEX wildlife.species_state;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### if_exists

```ruby
statement = QueryBuilder::CQL.drop_index(:species).if_exists

statement.to_s
# => "DROP INDEX IF EXISTS wildlife.species_state;"
```

## Operators

The statement doesn't use operators.
