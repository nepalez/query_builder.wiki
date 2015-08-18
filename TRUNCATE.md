Builds a ["TRUNCATE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/truncate_r.html).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.truncate(:species)

statement.to_s
# => "TRUNCATE species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `use(:keyspace)`

### use

```ruby
statement = QueryBuilder::CQL.truncate(:species).use(:wildlife)

statement.to_s
# => "TRUNCATE wildlife.species;"
```

## Operators

The statement doesn't use operators.
