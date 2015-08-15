Creates the AST for the ["DROP TYPE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#dropTypeStmt).

## Basic Usage

```ruby
statement = CQLBuilder.drop_type(:species)

statement.to_s
# => "DROP TYPE species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_exists`

### #if_exists

```ruby
statement = CQLBuilder.drop_type(:species).if_exists

statement.to_s
# => "DROP TYPE IF EXISTS species;"
```

## Operators

The statement doesn't use operators.
