This page documents current usage of apoc and any known alternative

|Location|Procedure|File|Notes|
|-|-|-|-|
|[CypherResolver](#cypher-resolver)|runFirstColumn|`src/schema/resolvers/field/cypher.ts`|-|
|Top level aggregate|runFirstColumn|`src/translate/create-aggregate-where-and-params.ts`|-|
|CreateProjectionAndParams|runFirstColumn|`/src/translate/create-projection-and-params.ts`|Multiple instances|
|Top level aggregate|runFirstColumn|`src/translate/translate-aggregate.ts`|-|
|Field aggregations|runFirstColumn|`src/translate/field-aggregations/create-field-aggregation.ts`|Multiple instances|
|Create Point|runFirstColumn|`src/translate/projection/elements/create-point-element.ts`|-|
|CreateElementWhere|runFirstColumn|`src/translate/where/create-element-where-and-params.ts`|Multiple Instances|

# Run First Column

## Cypher Resolver
Used for `@cypher` directive.

### Example

**Schema**
```graphql
type Movie {
  id: ID
  title: String
  topActor: Actor
    @cypher(
      statement: """
          MATCH (a:Person)-[]-(this) 
          RETURN a
      """
    )
}

type Actor {
  name: String
}
```

**Query**
```graphql
{
  movies {
    title
    topActor {
      name
    }
  }
}
```


**Cypher**
```cypher
MATCH (this:Movie)
RETURN this { 
    .title, 
    topActor: head([this_topActor IN apoc.cypher.runFirstColumn("MATCH (a:Person)-[]-(this) 
            RETURN a", {this: this}, false) | this_topActor { .name }]) 
} as this
```

### Alternative Cypher
```cypher
MATCH(m:Movie)
CALL {
    WITH m
    WITH m as this
    MATCH (a:Person)-[]-(this)
    RETURN a
}
WITH m, collect(a) as projection
RETURN m {.title, topActor: head([this_topActor IN projection | this_topActor { .name }]) }
```

### Considerations
* Return multiple items in an array vs a single by using `head` in the projection.
* We need to keep track of subqueries for projection.