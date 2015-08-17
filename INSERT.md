Builds the ["INSERT" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#deleteStmt).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.insert_into(:species)

statement.to_s
# => "INSERT INTO species () VALUES ();"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `use(keyspace)`
* `using(options)`
* `set(options)`
* `if_not_exists`

The modifiers can be applied many times at any order.

### #use

```ruby
statement = QueryBuilder::CQL.insert_into(:species).use(:wwf)

statement.to_s
# => "INSERT INTO wtf.species () VALUES ();"
```

### #using

```ruby
statement = QueryBuilder::CQL.insert_into(:species)
  .using(ttl: 300, timestamp: 100009323)

statement.to_s
# => "INSERT INTO species () VALUES () USING TTL 300 AND TIMESTAMP 100009323;"
```

### #set

```ruby
statement = QueryBuilder::CQL.insert_into(:species)
  .set(name: "tiger", weight: 300)

statement.to_s
# => "INSERT INTO species (name, weight) VALUES ('tiger', 300);"
```

Use hashes and arrays for values of CQL collections:

```ruby
statement = QueryBuilder::CQL.insert_into(:species)
  .set(names: ["tiger", "pantera tigra"], about: { weight: 300, length: 3 })

statement.to_s
# => "INSERT INTO species (names, about) VALUES (['tiger', 'pantera tigra'], {'weight': 300, 'length': 3});"
```

### #if_not_exists

```ruby
statement = QueryBuilder::CQL.insert_into(:species).if_not_exists

statement.to_s
# => "INSERT INTO species () VALUES () IF NOT EXISTS;"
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
