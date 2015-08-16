Builds a ["CREATE TYPE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#createTypeStmt).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.create_type(:species)

statement.to_s
# => "CREATE TYPE species ();"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_not_exists`
* `use(keyspace)`
* `field(name, type)`

The modifiers can be applied many times at any order.

### #if_not_exists

```ruby
statement = QueryBuilder::CQL.create_type(:species).if_not_exists

statement.to_s
# => "CREATE TYPE IF NOT EXISTS species ();"
```

### #use

```ruby
statement = QueryBuilder::CQL.create_type(:species).use(:wwf)

statement.to_s
# => "CREATE TYPE wwf.species ();"
```

### #field

```ruby
statement = QueryBuilder::CQL.create_type(:species)
  .field(:name, cql_frozen[:text])
  .field(:number, :int)

statement.to_s
# => "CREATE TYPE species (name FROZEN <text>, number int);"
```

Use operators:
* `cql_frozen[:type]` operator to make a type frozen (notice square brackets).
* `cql_map[:type, :type]`, `cql_set[:type]`, and `cql_list[:type]` for CQL collection types.

```ruby
statement = QueryBuilder::CQL.create_type(:species)
  .field(:name, :text)
  .field(:families, cql_set[:text])

statement.to_s
# => "CREATE TYPE species (name text, families SET<text>);"
```

## Operators

The statement uses operators:
* `cql_frozen` in the `field` type definition
* `cql_list` in the `field` type definition
* `cql_set` in the `field` type definition
* `cql_map` in the `field` type definition
