Creates the AST for the ["TRUNCATE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#truncateStmt).

## Basic Usage

```ruby
statement = CQLBuilder.truncate(:species)

statement.to_s
# => "TRUNCATE species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `use(:keyspace)`

### #use

```ruby
statement = CQLBuilder.truncate(:species).use(:wwf)

statement.to_s
# => "TRUNCATE wwf.species;"
```

## Operators

The statement doesn't use operators.
