Builds a ["CREATE AGGREGATE" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/create_UDA.html).

## Context

The statement can be built in the context of some **aggregate**.

```ruby
aggregate = QueryBuilder::CQL.keyspace(:wildlife).aggregate(:numAverage)
```

## Basic Usage

```ruby
statement = aggregate.create

statement.to_s
# => "CREATE AGGREGATE wildlife.numAverage;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `or_replace`
* `if_not_exists`
* `argument(name, type)`
* `sfunc(function_name)`
* `stype(type)`
* `finalfunc(function_name)`
* `initcond(value, value)`

### or_replace

```ruby
statement = aggregate.create
  .or_replace

statement.to_s
# => "CREATE OR REPLACE AGGREGATE wildlife.numAverage;"
```

### if_not_exists

```ruby
statement = aggregate.create
  .if_not_exists

statement.to_s
# => "CREATE AGGREGATE IF NOT EXISTS wildlife.numAverage;"
```

### argument

```ruby
statement = aggregate.create
  .argument(:input, :int)

statement.to_s
# => "CREATE AGGREGATE wildlife.numAverage (input int);"
```

### sfunc

```ruby
statement = aggregate.create
  .sfunc(:avgState)

statement.to_s
# => "CREATE AGGREGATE wildlife.numAverage SFUNC avgState;"
```

### stype

```ruby
statement = aggregate.create
  .stype(cql_tuple[:int, :bigint])

statement.to_s
# => "CREATE AGGREGATE wildlife.numAverage STYPE TUPLE<int, bigint>;"
```

### finalfunc

```ruby
statement = aggregate.create
  .finalfunc(:avgFinal)

statement.to_s
# => "CREATE AGGREGATE wildlife.numAverage FINALFUNC avgFinal;"
```

### initcond

```ruby
statement = aggregate.create
  .initcond(0, 0)

statement.to_s
# => "CREATE AGGREGATE wildlife.numAverage INITCOND (0, 0);"
```

## Operators

The statement uses operators:
* `cql_frozen`
* `cql_list`
* `cql_set`
* `cql_map`
* `cql_tuple`
