Builds the ["INSERT" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#deleteStmt).

## Context

The statement can be built in a context of some **table**:

```ruby
table = QueryBuilder::CQL.keyspace(:wildlife).table(:species)
```

## Basic Usage

```ruby
statement = table.insert

statement.to_s
# => "INSERT INTO wildlife.species () VALUES ();"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `using(options)`
* `set(options)`
* `if_not_exists`

The modifiers can be applied many times at any order.

### #using

```ruby
statement = table.insert
  .using(ttl: 300, timestamp: 100009323)

statement.to_s
# => "INSERT INTO wildlife.species () VALUES () USING TTL 300 AND TIMESTAMP 100009323;"
```

### #set

```ruby
statement = table.insert
  .set(name: "tiger", weight: 300)

statement.to_s
# => "INSERT INTO wildlife.species (name, weight) VALUES ('tiger', 300);"
```

Use hashes and arrays for values of CQL collections:

```ruby
statement = table.insert
  .set(names: ["tiger", "pantera tigra"], about: { weight: 300, length: 3 })

statement.to_s
# => "INSERT INTO wildlife.species (names, about) VALUES (['tiger', 'pantera tigra'], {'weight': 300, 'length': 3});"
```

### #if_not_exists

```ruby
statement = table.insert.if_not_exists

statement.to_s
# => "INSERT INTO wildlife.species () VALUES () IF NOT EXISTS;"
```

## Operators

The statement uses operators:
* `cql_element` in `set`, `if` and `where` modifiers
* `cql_inc` in `set` modifier
* `cql_dec` in `set` modifier
* `cql_in` in `where` or `if` modifiers
* `cql_lt` in `where` or `if` modifiers
* `cql_gt` in `where` or `if` modifiers
* `cql_lte` in `where` or `if` modifiers
* `cql_gte` in `where` or `if` modifiers
