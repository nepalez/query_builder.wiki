Builds the ["UPDATE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#deleteStmt).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.update(:species)

statement.to_s
# => "UPDATE species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `use(keyspace)`
* `using(options)`
* `set(options)`
* `where(options)`
* `if(options)`
* `if_exists`

The modifiers can be applied many times at any order.

### #use

```ruby
statement = QueryBuilder::CQL.update(:species).use(:wwf)

statement.to_s
# => "UPDATE wtf.species;"
```

### #using

```ruby
statement = QueryBuilder::CQL.update(:species)
  .using(ttl: 300, timestamp: 100009323)

statement.to_s
# => "UPDATE species USING TTL 300 AND TIMESTAMP 100009323;"
```

### #set

```ruby
statement = QueryBuilder::CQL.update(:species)
  .set(:name, "tiger", weight: 300)

statement.to_s
# => "UPDATE species SET name = 'tiger', weight = 300;"
```

Use operator `cql_element[column, key]` to refer element of CLQ collection (notice square brackets):

```ruby
statement = QueryBuilder::CQL.update(:species)
  .set(cql_element(:names, 1) => :cat)

statement.to_s
# => "UPDATE species SET names[1] = 'cat';"
```

Use operators `cql_inc` and `cql_dec` for incrementing/decrementing a counter (notice round brackets):

```ruby
statement = QueryBuilder::CQL.update(:species)
  .set(number: cql_inc(15))

statement.to_s
# => "UPDATE species SET number = number + 15;"
```

### #where

```ruby
statement = QueryBuilder::CQL.update(:species)
  .where(name: "cat", area: [:city, :suburbs])
  .where(number: gte(100))

statement.to_s
# => "UPDATE species WHERE name = 'cat' AND area IN ('city', 'suburbs') AND number >= 100;"
```

Use operators `cql_in`, `cql_lt`, `cql_gt`, `cql_lte`, `cql_gte` in the clause (notice round brackets).

Use operator `cql_element` just like in `set` modifier.

### #if

```ruby
statement = QueryBuilder::CQL.update(:species)
  .if(name: "Qiwi", state: ["extinct", :not_found])
  .if(number: lt(1))

statement.to_s
# => "UPDATE species IF name = 'Qiwi' AND state IN ('extinct', 'not_found') AND number < 1;"
```

Use operators just like in `where` modifier.

### #if_exists

```ruby
statement = QueryBuilder::CQL.update(:species).if_exists

statement.to_s
# => "UPDATE species IF EXISTS;"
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
