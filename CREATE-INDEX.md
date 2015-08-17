Builds a ["CREATE INDEX" CQL3 statement](http://docs.datastax.com/en/cql/3.3/cql/cql_reference/create_index_r.html).

## Basic Usage

```ruby
statement = QueryBuilder::CQL.create_index(:species_state).on(:species)

statement.to_s
# => "CREATE INDEX species_state ON species ();"
```

A custom index is created when no name is set:

```ruby
statement = QueryBuilder::CQL.create_index.on(:species)

statement.to_s
# => "CREATE CUSTOM INDEX ON species ();"
```

## Modifiers (Clauses)

The statement supports modifiers:
* `use(keyspace)`
* `if_not_exists`
* `columns(*columns)`
* `using(options)`
* `with(options)`

The modifiers can be applied many times at any order.

### #use

```ruby
statement = QueryBuilder::CQL.create_index(:species_state).on(:species)
  .use(:wwf)

statement.to_s
# => "CREATE INDEX species_state ON wwf.species ();"
```

### #if_not_exists

```ruby
statement = QueryBuilder::CQL.create_index(:species_state).on(:species)
  .if_not_exists

statement.to_s
# => "CREATE INDEX IF NOT EXISTS species_state ON species ();"
```

### #columns

```ruby
statement = QueryBuilder::CQL.create_index(:species_state).on(:species)
  .columns([:id, :priority], :state)

statement.to_s
# => "CREATE INDEX species_state ON species ((id, priority), state);"
```

Notice the usage of the array for the composite partition key `(id, priority)`.

Use `cql_keys` operator to provide index on map collection keys (notice square brackets):

```ruby
statement = QueryBuilder::CQL.create_index(:species_state).on(:species)
  .columns(cql_keys[:state])

statement.to_s
# => "CREATE INDEX species_state ON species (KEYS(state));"
```

Use `cql_entries` operator to provide index on map entries (notice square brackets):

```ruby
statement = QueryBuilder::CQL.create_index(:species_state).on(:species)
  .columns(cql_entries[:state])

statement.to_s
# => "CREATE INDEX species_state ON species (ENTRIES(state));"
```

Use `cql_full` operator to provide index on a full frozen collection (notice square brackets):

```ruby
statement = QueryBuilder::CQL.create_index(:species_state).on(:species)
  .columns(cql_full[:state])

statement.to_s
# => "CREATE INDEX species_state ON species (FULL(state));"
```

### #using

```ruby
statement = QueryBuilder::CQL.create_index(:species_state).on(:species)
  .using("path.to.the.IndexClass")

statement.to_s
# => "CREATE INDEX species_state ON species () USING 'path.to.the.IndexClass';"
```

### #with

```ruby
statement = QueryBuilder::CQL.create_index(:species_state).on(:species)
  .with(storage: "/mnt/ssd/indexes/")

statement.to_s
# => "CREATE INDEX species_state ON species () WITH OPTIONS = {'storage': '/mnt/ssd/indexes/'};"
```

## Operators

The statement uses operators to provide collection keys in `columns` statement:
* `cql_keys`
* `cql_entries`
* `cql_full`
