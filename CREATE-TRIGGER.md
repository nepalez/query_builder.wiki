Builds a ["CREATE TRIGGER" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/trigger_r.html).

## Context

The statement can be built in a context of some **trigger**:

```ruby
trigger = QueryBuilder::CQL
  .keyspace(:wildlife)
  .table(:species)
  .trigger(:javaTrigger)
```

## Basic Usage

```ruby
statement = trigger.create

statement.to_s
# => "CREATE TRIGGER javaTrigger ON wildlife.species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_not_exists`
* `using(options)`

The modifiers can be applied many times at any order.

### #if_not_exists

```ruby
statement = trigger.create
  .if_not_exists

statement.to_s
# => "CREATE TRIGGER IF NOT EXISTS javaTrigger ON wildlife.species;"
```

### #using

```ruby
statement = trigger.create
  .using("org.apache.cassandra.triggers.InvertedIndex")

statement.to_s
# => "CREATE TRIGGER javaTrigger ON wildlife.species USING 'org.apache.cassandra.triggers.InvertedInde';"
```

## Operators

The statement doesn't use operators.
