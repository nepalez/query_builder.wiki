Builds a ["DROP FUNCTION" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/drop_function.html).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.drop_function(:count_species)

statement.to_s
# => "DROP FUNCTION count_species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `use(keyspace)`
* `if_exists`

### #if_exists

```ruby
statement = QueryBuilder::CQL.drop_function(:count_species).if_exists

statement.to_s
# => "DROP FUNCTION IF EXISTS count_species;"
```

### #use

```ruby
statement = QueryBuilder::CQL.drop_function(:count_species).use(:wwf)

statement.to_s
# => "DROP FUNCTION wwf.count_species;"
```

## Operators

The statement doesn't use operators.
