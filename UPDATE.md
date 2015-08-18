Builds the ["UPDATE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/update_r.html).

## Context

The statement can be built in a context of some **table**:

```ruby
table = QueryBuilder::CQL.keyspace(:wildlife).table(:species)
```

## Basic Usage

```ruby
statement = table.update(name: :tiger, weight: 300)

statement.to_s
# => "UPDATE wildlife.species SET name = 'tiger', weight = 300;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `update(options)`
* `using(options)`
* `where(options)`
* `if(options)`
* `if_exists`

The modifiers can be applied many times at any order.

### update

The method call can be repeated to add new values to the statement:

```ruby
statement = table
  .update(name: :tiger)
  .update(weight: 300)

statement.to_s
# => "UPDATE wildlife.species SET name = 'tiger', weight = 300;"
```

Use operator `cql_element[column, key]` to refer element of CLQ collection (notice square brackets):

```ruby
statement = table.update(cql_element(:names, 1) => :cat)

statement.to_s
# => "UPDATE wildlife.species SET names[1] = 'cat';"
```

Use operators `cql_inc` and `cql_dec` for incrementing/decrementing a counter (notice round brackets):

```ruby
statement = table.update(number: cql_inc(15))

statement.to_s
# => "UPDATE wildlife.species SET number = number + 15;"
```

### using

```ruby
statement = table.update(name: :tiger)
  .using(ttl: 300, timestamp: 100009323)

statement.to_s
# => "UPDATE wildlife.species SET name = 'tiger' USING TTL 300 AND TIMESTAMP 100009323;"
```

### where

```ruby
statement = table.update(name: :tiger)
  .where(name: "cat", area: [:jungle, :forest])
  .where(weight: gte(5))

statement.to_s
# => "UPDATE wildlife.species SET name = 'tiger' WHERE name = 'cat' AND area IN ('jungle', 'forest') AND weight >= 5;"
```

Use operators `cql_in`, `cql_lt`, `cql_gt`, `cql_lte`, `cql_gte` in the clause (notice round brackets).

Use operator `cql_element` just like in `update` modifier.

### if

```ruby
statement = table.update(name: "Qiwi (extinct)")
  .if(name: "Qiwi", state: ["extinct", :not_found])
  .if(number: lt(1))

statement.to_s
# => "UPDATE wildlife.species SET name = 'Qiwi (extinct)' IF name = 'Qiwi' AND state IN ('extinct', 'not_found') AND number < 1;"
```

Use operators just like in `where` modifier.

### if_exists

```ruby
statement = table.update(name: :mammoth).if_exists

statement.to_s
# => "UPDATE wildlife.species SET name = 'mammoth' IF EXISTS;"
```

## Operators

The statement uses operators:
* `cql_element` in `update`, `if` and `where` modifiers
* `cql_inc` in `update` modifier
* `cql_dec` in `update` modifier
* `cql_in` in `where` or `if` modifiers
* `cql_lt` in `where` or `if` modifiers
* `cql_gt` in `where` or `if` modifiers
* `cql_lte` in `where` or `if` modifiers
* `cql_gte` in `where` or `if` modifiers
