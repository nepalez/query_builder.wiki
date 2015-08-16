Builds a ["DROP TRIGGER" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#dropTriggerStmt).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.drop_trigger(:updateSpecies)

statement.to_s
# => "DROP TRIGGER updateSpecies;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`
* `on(table)`

### #if_exists

```ruby
statement = QueryBuilder::CQL.drop_trigger(:updateSpecies).if_exists

statement.to_s
# => "DROP TRIGGER IF EXISTS updateSpecies;"
```

### #on

```ruby
statement = QueryBuilder::CQL.drop_trigger(:updateSpecies).on(:species)

statement.to_s
# => "DROP TRIGGER updateSpecies ON species;"
```

## Operators

The statement doesn't use operators.
