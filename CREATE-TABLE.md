Builds a ["CREATE TABLE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/create_table_r.html).

## Context

The statement can be built in a context of some **table**:

```ruby
table = QueryBuilder::CQL.keyspace(:wildlife).table(:species)
```

## Basic Usage

```ruby
statement = table.create

statement.to_s
# => "CREATE TABLE wildlife.species ();"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `if_not_exists`
* `add(name, type, static: false)`
* `primary_key(*columns)`
* `with(options)`
* `clustering_order(column_name, order = :asc)`
* `compact_storage`

The modifiers can be applied many times at any order.

### if_not_exists

```ruby
statement = table.create
  .if_not_exists

statement.to_s
# => "CREATE TABLE IF NOT EXISTS wildlife.species ();"
```

### add

```ruby
statement = table.create
  .add(:name, cql_frozen[:text])
  .add(:number, :int)
  .add(:version, :int, static: true)

statement.to_s
# => "CREATE TABLE wildlife.species (name FROZEN <text>, number int, version int STATIC);"
```

Use operators:
* `cql_frozen[:type]` operator to make a type frozen (notice square brackets).
* `cql_map[:type, :type]`, `cql_set[:type]`, and `cql_list[:type]` for CQL collection types.

```ruby
statement = table.create
  .add(:families, cql_set[:text])

statement.to_s
# => "CREATE TABLE wildlife.species (families SET<text>);"
```

### primary_key

```ruby
statement = table.create
  .add(:name, :text)
  .add(:family, :text)
  .add(:count, :int)
  .primary_key(:name, :family)

statement.to_s
# => "CREATE TABLE wildlife.species (name text, family text, count int, PRIMARY KEY (name, family));"
```

Use the `cql_composite[*columns]` to create composed partition key (notice square brackets):

```ruby
statement = table.create
  .primary_key(cql_composite[:name, :family], :place)

statement.to_s
# => "CREATE TABLE wildlife.species (PRIMARY KEY ((name, family), place));"
```

### with

```ruby
statement = table.create
  .with(read_repair_chance: 1.0)
  .with(compaction: { class: :SizeTieredCompactionStrategy, min_threshold: 6 })

statement.to_s
# => "CREATE TABLE wildlife.species () WITH read_repair_change = 1.0 AND compaction = {'class': 'SizeTieredCompactionStrategy', 'min_threshold': 6};"
```

### clustering_order

```ruby
statement = table.create
  .clustering_order(:name)

statement.to_s
# => "CREATE TABLE wildlife.species () WITH CLUSTERING ORDER BY (name ASC);"
```

Use the second argument `:desc` to make the order descending:

```ruby
statement = QueryBuilder::CQL.create_table(:species).clustering_order(:name, :desc)

statement.to_s
# => "CREATE TABLE wildlife.species () WITH CLUSTERING ORDER BY (name DESC);"
```

### compact_storage

```ruby
statement = table.create
  .compact_storage

statement.to_s
# => "CREATE TABLE wildlife.species () WITH COMPACT STORAGE;"
```

## Operators

The statement uses operators:
* `cql_frozen`
* `cql_list`
* `cql_set`
* `cql_map`
* `cql_tuple`
* `cql_composite`
