Builds a ["DROP TABLE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#dropTableStmt).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.drop_table(:species)

statement.to_s
# => "DROP TABLE species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `use(:keyspace_name)`
* `if_exists`

### #if_exists

```ruby
statement = QueryBuilder::CQL.drop_table(:species).if_exists

statement.to_s
# => "DROP TABLE IF EXISTS species;"
```

### #use

```ruby
statement = QueryBuilder::CQL.drop_table(:species).use(:wwf)

statement.to_s
# => "DROP TABLE wwf.species;"
```

## Operators

The statement doesn't use operators.
