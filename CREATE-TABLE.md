Builds a ["CREATE TABLE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#createTableStmt).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.create_table(:species)

statement.to_s
# => "CREATE TABLE species ();"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_not_exists`
* `use(:keyspace_name)`
* `column(name, type, static: false)`
* `primary_key(*columns)`
* `with(hash)`
* `clustering_order(column_name, order = :asc)`
* `compact_storage`

The modifiers can be applied many times at any order.

### #if_not_exists

```ruby
statement = QueryBuilder::CQL.create_table(:species).if_not_exists

statement.to_s
# => "CREATE TABLE IF NOT EXISTS species ();"
```

### #use

```ruby
statement = QueryBuilder::CQL.create_table(:species).use(:wwf)

statement.to_s
# => "CREATE TABLE wwf.species ();"
```

### #column

```ruby
statement = QueryBuilder::CQL.create_table(:species)
  .column(:name, cql_frozen[:text])
  .column(:number, :int)
  .column(:version, :int, static: true)

statement.to_s
# => "CREATE TABLE species (name FROZEN <text>, number int, version int STATIC);"
```

Use operators:
* `cql_frozen[:type]` operator to make a type frozen (notice square brackets).
* `cql_map[:type, :type]`, `cql_set[:type]`, and `cql_list[:type]` for CQL collection types.

```ruby
statement = QueryBuilder::CQL.create_table(:species)
  .column(:families, cql_set[:text])

statement.to_s
# => "CREATE TABLE species (families SET<text>);"
```

### #primary_key

```ruby
statement = QueryBuilder::CQL.create_table(:species)
  .column(:name, :text)
  .column(:family, :text)
  .column(:count, :int)
  .primary_key(:name, :family)

statement.to_s
# => "CREATE TABLE species (name text, family text, count int, PRIMARY KEY (name, family));"
```

Use the `cql_composed[*columns]` to create composed partition key (notice square brackets):

```ruby
statement = QueryBuilder::CQL.create_table(:species)
  .primary_key(cql_composed[:name, :family], :place)

statement.to_s
# => "CREATE TABLE species (PRIMARY KEY ((name, family), place));"
```

### #with

```ruby
statement = QueryBuilder::CQL.create_table(:species)
  .with(read_repair_chance: 1.0)
  .with(compaction: { class: :SizeTieredCompactionStrategy, min_threshold: 6 })

statement.to_s
# => "CREATE TABLE species () WITH read_repair_change = 1.0 AND compaction = {'class': 'SizeTieredCompactionStrategy', 'min_threshold': 6};"
```

### #clustering_order

```ruby
statement = QueryBuilder::CQL.create_table(:species).clustering_order(:name)

statement.to_s
# => "CREATE TABLE species () WITH CLUSTERING ORDER BY (name ASC);"
```

Use the second argument `:desc` to make the order descending:

```ruby
statement = QueryBuilder::CQL.create_table(:species).clustering_order(:name, :desc)

statement.to_s
# => "CREATE TABLE species () WITH CLUSTERING ORDER BY (name DESC);"
```

### #compact_storage

```ruby
statement = QueryBuilder::CQL.create_table(:species).compact_storage

statement.to_s
# => "CREATE TABLE species () WITH COMPACT STORAGE;"
```

## Operators

The statement uses operators:
* `cql_frozen` in the `column` type definition
* `cql_list` in the `column` type definition
* `cql_set` in the `column` type definition
* `cql_map` in the `column` type definition
* `cql_composed` in the `primary_key` partition definition
