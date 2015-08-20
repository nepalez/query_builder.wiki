Builds a ["SELECT" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/select_r.html).

## Context

The statement can be built in a context of some **table**:

```ruby
table = QueryBuilder::CQL.keyspace(:wildlife).table(:species)
```

## Basic Usage

```ruby
statement = keyspace.select

statement.to_s
# => "SELECT * FROM wildlife.species;"
```

Use list of columns:

```ruby
statement = keyspace.select(:id, :name)

statement.to_s
# => "SELECT id, name FROM wildlife.species;"
```

Use hash for renaming:

```ruby
statement = keyspace.select(id: :uuid)

statement.to_s
# => "SELECT uuid AS id FROM wildlife.species;"
```

Operators `cql_ttl` and `cql_writetime` for the corresponding functions (notice square brackets):

```ruby
statement = keyspace.select(cql_ttl[:id], cql_writetime[:name])

statement.to_s
# => "SELECT TTL(id), WRITETIME(name) FROM wildlife.species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `select(options)`
* `count(nil|1)`
* `distinct`
* `where(options)`
* `where_clustered(options)`
* `order(name, :asc|:desc)`
* `limit(value)`
* `allow_filtering`

### select

Adds columns to selection:

```ruby
statement = keyspace.select(:id)
  .select(:name)

statement.to_s
# => "SELECT id, name FROM wildlife.species;"
```

The syntax is the same as for the statement builder.

### count

```ruby
statement = keyspace.select.count

statement.to_s
# => "SELECT COUNT(*) FROM wildlife.species;"
```

```ruby
statement = keyspace.select.count(1)

statement.to_s
# => "SELECT COUNT(1) FROM wildlife.species;"
```

### distinct

```ruby
statement = keyspace.select(:name)
  .distinct

statement.to_s
# => "SELECT DISTINCT name FROM wildlife.species;"
```

### where

```ruby
statement = keyspace.select
  .where(id: cql_gte(3))
  .where(id: cql_lt(10), area: cql_in["park", "garden"])
  .where(cql_element[:names, 1] => :cat)

statement.to_s
# => "SELECT * FROM wildlife.species WHERE id >= 3 AND id > 10 AND area IN ('park', 'garden') AND names[1] = 'cat';"
```

Use operators:
* `cql_lt`, `cql_gt`, `cql_lte`, `cql_gte`, `cql_in` in the clause (notice round brackets).
* `cql_element[column, key]` to refer element of CLQ collection (notice square brackets).
* `cql_token[column]` and `cql_token_value[value]` for the TOKEN clause (notice square brackets).

```ruby
statement = keyspace.select
  .where(cql_token[:name] => cql_lt(cql_token_value(:alias))

statement.to_s
# => "SELECT * FROM wildlife.species WHERE TOKEN(name) < TOKEN('alias');"
```

Use array, hash and `cql_tuple_value` for the corresponding values:

```ruby
statement = keyspace.select
  .where(desc: cql_tuple_value[:tiger, :cat])
  .where(families: [:cats])
  .where(about: {area: :forest})

statement.to_s
# => "SELECT * FROM wildlife.species WHERE desc = (tiger, cat) AND families = ['cats'] AND about = {'area': 'forest'};"
```

### where_clustered

```ruby
statement = keyspace.select
  .where_clustered(name: :tiger, family: :cat)

statement.to_s
# => "SELECT * FROM wildlife.species WHERE (name, family) = (tiger, cat);"
```

### order

```ruby
statement = keyspace.select
  .order(name, :desc)

statement.to_s
# => "SELECT * FROM wildlife.species ORDER BY name DESC;"
```

### limit

```ruby
statement = keyspace.select
  .limit(10)

statement.to_s
# => "SELECT * FROM wildlife.species LIMIT 10;"
```

### allow_filtering

```ruby
statement = keyspace.select
  .allow_filtering

statement.to_s
# => "SELECT * FROM wildlife.species ALLOW FILTERING;"
```

## Operators

The statement uses operators:
* `cql_element`
* `cql_gt`
* `cql_gte`
* `cql_in`
* `cql_list`
* `cql_lt`
* `cql_lte`
* `cql_token`
* `cql_token_value`
* `cql_ttl`
* `cql_tuple_value`
* `cql_writetime`
