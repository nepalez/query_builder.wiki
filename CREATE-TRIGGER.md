Builds a ["CREATE TRIGGER" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/trigger_r.html).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.create_trigger(:javaTrigger)

statement.to_s
# => "CREATE TRIGGER javaTrigger;"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `on(table)`
* `use(keyspace)`
* `if_not_exists`
* `using(options)`

The modifiers can be applied many times at any order.

### #use

```ruby
statement = QueryBuilder::CQL.create_trigger(:javaTrigger)
  .on(:species)

statement.to_s
# => "CREATE TRIGGER javaTrigger ON species;"
```

### #use

```ruby
statement = QueryBuilder::CQL.create_trigger(:javaTrigger).on(:species)
  .use(:wwf)

statement.to_s
# => "CREATE TRIGGER javaTrigger ON wwf.species;"
```

### #if_not_exists

```ruby
statement = QueryBuilder::CQL.create_trigger(:javaTrigger)
  .if_not_exists

statement.to_s
# => "CREATE TRIGGER IF NOT EXISTS javaTrigger ON species;"
```

### #using

```ruby
statement = QueryBuilder::CQL.create_trigger(:javaTrigger).on(:species)
  .using("org.apache.cassandra.triggers.InvertedIndex")

statement.to_s
# => "CREATE TRIGGER javaTrigger ON species USING 'org.apache.cassandra.triggers.InvertedInde';"
```

## Operators

The statement doesn't use operators.
