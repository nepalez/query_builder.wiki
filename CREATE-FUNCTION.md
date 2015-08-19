Builds a ["CREATE FUNCTION" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/create_UDF.html).

## Context

The statement can be built in the context of some **function**.

```ruby
function = QueryBuilder::CQL.keyspace(:wildlife).function(:count_species)
```

## Basic Usage

Call the `create` method with mandatory language and body:

```ruby
statement = function.create(:java, "return MyClass.count(input));")

statement.to_s
# => "CREATE FUNCTION wildlife.count_species () RETURNS NULL ON NULL INPUT LANGUAGE 'java' AS 'return MyClass.count(input));';"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `or_replace`
* `if_not_exists`
* `argument(name, type)`
* `returns(type)`
* `called_on_null`

### or_replace

```ruby
statement = function.create(:java, "return MyClass.count(input));")
  .or_replace

statement.to_s
# => "CREATE OR REPLACE FUNCTION wildlife.count_species () RETURNS NULL ON NULL INPUT LANGUAGE 'java' AS 'return MyClass.count(input));';"
```

### if_not_exists

```ruby
statement = function.create(:java, "return MyClass.count(input));")
  .if_not_exists

statement.to_s
# => "CREATE FUNCTION IF NOT EXISTS wildlife.count_species () RETURNS NULL ON NULL INPUT LANGUAGE 'java' AS 'return MyClass.count(input));';"
```

### argument

```ruby
statement = function.create(:java, "return MyClass.count(input));")
  .argument(:input, :double)

statement.to_s
# => "CREATE FUNCTION wildlife.count_species (input double) RETURNS NULL ON NULL INPUT LANGUAGE 'java' AS 'return MyClass.count(input));';"
```

### returns

```ruby
statement = function.create(:java, "return MyClass.count(input));")
  .returns(:int)

statement.to_s
# => "CREATE FUNCTION wildlife.count_species () RETURNS NULL ON NULL INPUT RETURNS int LANGUAGE 'java' AS 'return MyClass.count(input));';"
```

### called_on_null

```ruby
statement = function.create(:java, "return MyClass.count(input));")
  .called_on_null

statement.to_s
# => "CREATE FUNCTION wildlife.count_species () CALLED ON NULL INPUT LANGUAGE 'java' AS 'return MyClass.count(input));';"
```

## Operators

The statement uses operators:
* `cql_frozen`
* `cql_list`
* `cql_set`
* `cql_map`
* `cql_tuple`
