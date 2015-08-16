Builds the ["DELETE" CQL3 statement](https://cassandra.apache.org/doc/cql3/CQL.html#deleteStmt).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.delete_from(:species)

statement.to_s
# => "DELETE FROM species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `use(keyspace)`
* `using(options)`
* `values(*columns)` or `value(column)`
* `where(options)`
* `if(options)`
* `if_exists`

The modifiers can be applied many times at any order.

### #use

```ruby
statement = QueryBuilder::CQL.delete_from(:species).use(:wwf)

statement.to_s
# => "DELETE FROM wtf.species;"
```

### #using

```ruby
statement = QueryBuilder::CQL.delete_from(:species)
  .using(ttl: 300, timestamp: 100009323)

statement.to_s
# => "DELETE FROM species USING TTL 300 AND TIMESTAMP 100009323;"
```

### #values (value)

```ruby
statement = QueryBuilder::CQL.delete_from(:species)
  .values(:name, :number)
  .value(cql_element[:places, 1])

statement.to_s
# => "DELETE name, number, places[1] FROM species;"
```

Use operator `cql_element` to refer element of the CQL collection (notice square brackets):

### #where

```ruby
statement = QueryBuilder::CQL.delete_from(:species)
  .where(name: "Qiwi", state: cql_in("extinct", :not_found))
  .where(number: lt(1))

statement.to_s
# => "DELETE FROM species WHERE name = 'Qiwi' AND state IN ('extinct', 'not_found') AND number < 1;"
```

Use operators `cql_in`, `cql_lt`, `cql_gt`, `cql_lte`, `cql_gte` in the clause (notice round brackets in the operators).

Use operator `cql_element` like in `values` modifier.

```ruby
statement = QueryBuilder::CQL.delete_from(:species).when(cql_element[:names, 1] => "Qiwi")

statement.to_s
# => "DELETE FROM species WHERE names[1] = 'Qiwi';"
```

### #if

```ruby
statement = QueryBuilder::CQL.delete_from(:species)
  .if(name: "Qiwi", state: ["extinct", :not_found])
  .if(number: lt(1))

statement.to_s
# => "DELETE FROM species IF name = 'Qiwi' AND state IN ('extinct', 'not_found') AND number < 1;"
```

Use operators like in `where` modifier.

### #if_exists

```ruby
statement = QueryBuilder::CQL.delete_from(:species).if_exists

statement.to_s
# => "DELETE FROM species IF EXISTS;"
```

## Operators

The statement uses operators:
* `cql_element` in `values`, `if` and `where` modifiers
* `cql_in` in `where` or `if` modifiers
* `cql_lt` in `where` or `if` modifiers
* `cql_gt` in `where` or `if` modifiers
* `cql_lte` in `where` or `if` modifiers
* `cql_gte` in `where` or `if` modifiers
