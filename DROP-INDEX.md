Builds a ["DROP INDEX" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#dropIndexStmt).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.drop_index(:species)

statement.to_s
# => "DROP INDEX species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `use(keyspace)`
* `if_exists`

### #if_exists

```ruby
statement = QueryBuilder::CQL.drop_index(:species).if_exists

statement.to_s
# => "DROP INDEX IF EXISTS species;"
```

### #use

```ruby
statement = QueryBuilder::CQL.drop_index(:species).use(:wwf)

statement.to_s
# => "DROP INDEX wwf.species;"
```

## Operators

The statement doesn't use operators.
