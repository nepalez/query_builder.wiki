Builds the ["INSERT" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/insert_r.html).

## Context

The statement can be built in a context of some **table**:

```ruby
table = QueryBuilder::CQL.keyspace(:wildlife).table(:species)
```

## Basic Usage

```ruby
statement = table.insert(name: "tiger", weight: 300)

statement.to_s
# => "INSERT INTO wildlife.species (name, weight) VALUES ('tiger', 300);"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `insert(options)`
* `using(options)`
* `if_not_exists`

The modifiers can be applied many times at any order.

### insert

The method can be repeated to add new values to the statement:

```ruby
statement = table
  .insert(name: "tiger")
  .insert(weight: 300)

statement.to_s
# => "INSERT INTO wildlife.species (name, weight) VALUES ('tiger', 300);"
```

Use hashes and arrays for values of CQL collections:

```ruby
statement = table
  .insert(names: ["tiger", "pantera tigra"])
  .insert(description: { weight: 300, size: 3 })

statement.to_s
# => "INSERT INTO wildlife.species (names, description) VALUES (['tiger', 'pantera tigra'], {'weight': 300, 'size': 3});"
```

### using

```ruby
statement = table.insert(name: :tiger)
  .using(ttl: 300, timestamp: 100009323)

statement.to_s
# => "INSERT INTO wildlife.species (name) VALUES ('tiger') USING TTL 300 AND TIMESTAMP 100009323;"
```

### if_not_exists

```ruby
statement = table.insert(name: :tiger).if_not_exists

statement.to_s
# => "INSERT INTO wildlife.species (name) VALUES ('tiger') IF NOT EXISTS;"
```

## Operators

The statement uses operators:
* `cql_element` in `insert`, `if` and `where` modifiers
* `cql_inc` in `insert` modifier
* `cql_dec` in `insert` modifier
* `cql_in` in `where` or `if` modifiers
* `cql_lt` in `where` or `if` modifiers
* `cql_gt` in `where` or `if` modifiers
* `cql_lte` in `where` or `if` modifiers
* `cql_gte` in `where` or `if` modifiers
