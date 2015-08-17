Builds a ["TRUNCATE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#truncateStmt).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.truncate(:species)

statement.to_s
# => "TRUNCATE species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `use(:keyspace)`

### #use

```ruby
statement = QueryBuilder::CQL.truncate(:species).use(:wildlife)

statement.to_s
# => "TRUNCATE wildlife.species;"
```

## Operators

The statement doesn't use operators.
