Builds a ["DROP AGGREGATE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/drop_UDA.html).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.drop_aggregate("numAverage")

statement.to_s
# => "DROP AGGREGATE numAverage;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `use(keyspace)`
* `if_exists`

### #if_exists

```ruby
statement = QueryBuilder::CQL.drop_aggregate("numAverage").if_exists

statement.to_s
# => "DROP AGGREGATE IF EXISTS numAverage;"
```

### #use

```ruby
statement = QueryBuilder::CQL.drop_aggregate("numAverage").use(:wwf)

statement.to_s
# => "DROP AGGREGATE wwf.numAverage;"
```

## Operators

The statement doesn't use operators.
