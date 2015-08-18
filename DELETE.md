Builds the ["DELETE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/drop_function.html).

## Context

The statement can be built in a context of some **table**:

```ruby
table = QueryBuilder::CQL.keyspace(:wildlife).table(:species)
```

## Basic Usage

```ruby
statement = table.delete

statement.to_s
# => "DELETE FROM wildlife.species;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `delete(*columns)`
* `using(options)`
* `where(options)`
* `if(options)`
* `if_exists`

The modifiers can be applied many times at any order.

### delete

The command can be repeated to add columns to the statement:

```ruby
statement = table
  .delete(:name, :number)
  .delete(cql_element[:places, 1])

statement.to_s
# => "DELETE name, number, places[1] FROM wildlife.species;"
```

Use operator `cql_element` to refer element of the CQL collection (notice square brackets):

### using

```ruby
statement = table.delete
  .using(ttl: 300, timestamp: 100009323)

statement.to_s
# => "DELETE FROM wildlife.species USING TTL 300 AND TIMESTAMP 100009323;"
```

### where

```ruby
statement = table.delete
  .where(name: "Qiwi", state: cql_in("extinct", :not_found))
  .where(number: lt(1))

statement.to_s
# => "DELETE FROM wildlife.species WHERE name = 'Qiwi' AND state IN ('extinct', 'not_found') AND number < 1;"
```

Use operators `cql_in`, `cql_lt`, `cql_gt`, `cql_lte`, `cql_gte` in the clause (notice round brackets in the operators).

Use operator `cql_element` like in `values` modifier.

```ruby
statement = table.delete
  .when(cql_element[:names, 1] => "Qiwi")

statement.to_s
# => "DELETE FROM wildlife.species WHERE names[1] = 'Qiwi';"
```

### if

```ruby
statement = table.delete
  .if(name: "Qiwi", state: ["extinct", :not_found])
  .if(number: lt(1))

statement.to_s
# => "DELETE FROM wildlife.species IF name = 'Qiwi' AND state IN ('extinct', 'not_found') AND number < 1;"
```

Use operators like in `where` modifier.

### if_exists

```ruby
statement = table.delete
  .if_exists

statement.to_s
# => "DELETE FROM wildlife.species IF EXISTS;"
```

## Operators

The statement uses operators:
* `cql_element` in `values`, `if` and `where` modifiers
* `cql_in` in `where` or `if` modifiers
* `cql_lt` in `where` or `if` modifiers
* `cql_gt` in `where` or `if` modifiers
* `cql_lte` in `where` or `if` modifiers
* `cql_gte` in `where` or `if` modifiers
