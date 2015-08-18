Builds a ["DROP TRIGGER" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/drop_trigger_r.html).

## Context

The statement can be built in a context of some **trigger**:

```ruby
trigger = QueryBuilder::CQL
  .keyspace(:wildlife)
  .table(:species)
  .trigger(:updateSpecies)
```

## Basic Usage

```ruby
statement = trigger.drop

statement.to_s
# => "DROP TRIGGER updateSpecies ON wildlife.species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### if_exists

```ruby
statement = trigger.drop.if_exists

statement.to_s
# => "DROP TRIGGER IF EXISTS updateSpecies ON wildlife.species;"
```

## Operators

The statement doesn't use operators.
