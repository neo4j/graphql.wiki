This page documents current usage of apoc and any known alternative

|Location|Procedure|File|Notes|
|-|-|-|-|
|[CypherResolver](#cypher-resolver)|runFirstColumn|`src/schema/resolvers/field/cypher.ts`|-|
|[Aggregate Where](#aggregate-where)|runFirstColumn|`src/translate/create-aggregate-where-and-params.ts`|-|
|[String aggregations](#string-aggregations)|runFirstColumn|`src/translate/translate-aggregate.ts`|Solved in [#1679](https://github.com/neo4j/graphql/pull/1679)|
|Field aggregations|runFirstColumn|`src/translate/field-aggregations/create-field-aggregation.ts`|Multiple instances|
|CreateProjectionAndParams|runFirstColumn|`src/translate/create-projection-and-params.ts`|Multiple instances|
|[Query Points](#query-points)|runFirstColumn|`src/translate/projection/elements/create-point-element.ts`|-|
|[Create Element Where](#create-element-where)|runFirstColumn|`src/translate/where/create-element-where-and-params.ts`|Multiple Instances|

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

## Aggregate Where
Use for aggregation where (e.g. count)

### Example

**Schema**
```graphql
type User {
	name: String!
}

type Post {
	content: String!
	likes: [User!]! @relationship(type: "LIKES", direction: IN)
}
```

**Query**
```graphql
{
	posts(where: { likesAggregate: { count: 10 } }) {
		content
	}
}
```

**Cypher**
```cypher
MATCH (this:Post)
WHERE apoc.cypher.runFirstColumn(" MATCH (this)<-[this_likesAggregate_edge:LIKES]-(this_likesAggregate_node:User)
RETURN count(this_likesAggregate_node) = $this_likesAggregate_count
", { this: this, this_likesAggregate_count: $this_likesAggregate_count }, false )
RETURN this { .content } as this
```

### Alternative Cypher

```cypher
MATCH(this:Post)
CALL {
    WITH this
    MATCH(this)<-[:LIKES]-(u:User)
    RETURN count(u) as agg_count
}
WITH *
WHERE agg_count=10
RETURN m {.title} as this
```

### Considerations
* Keep track of subqueries for where statement.

## String aggregations
Aggregations use first column for string returns in aggregation

### Example

**Schema**
```graphql
type Movie {
    title: String!
}
```

**Query**
```graphql
{
moviesAggregate {
    title {
	shortest
        }
    }
}
```

**Cypher**
```cypher
MATCH (this:Movie)
RETURN { title: { shortest:
reduce(shortest = collect(this.title)[0], current IN collect(this.title) | apoc.cypher.runFirstColumn("
	RETURN
	CASE size(current) < size(shortest)
	WHEN true THEN current
	ELSE shortest
	END AS result
", { current: current, shortest: shortest }, false))
  }
}
```

### Alternative Cypher

```cypher
MATCH (this:Movie)
RETURN { title: { shortest:
reduce(shortest = collect(this.title)[0], current IN collect(this.title) | 
	CASE size(current) < size(shortest)
	WHEN true THEN current
	ELSE shortest
	END
	)
}} as this
```

## Query Points

### Example

**Schema**
```graphql
type PointContainer {
  point: Point
}
```

**Query**
```graphql
{
  pointContainers(where: { point: { longitude: 1.0, latitude: 2.0 } }) {
    point {
      longitude
      latitude
      crs
    }
  }
}
```

**Cypher**
```cypher
MATCH (this:PointContainer)
WHERE this.point = point($this_point)
RETURN this { point: apoc.cypher.runFirstColumn('RETURN
            CASE this.point IS NOT NULL
            	WHEN true THEN { point: this.point, crs: this.point.crs }
            	ELSE NULL
            END AS result',{ this: this },false) 
} as this
```

### Alternative Cypher
```cypher
MATCH(this:PointContainer)
WITH this,
CASE this.point IS NOT NULL
  WHEN true THEN {point: this.point, crs: this.point.crs}
  ELSE NULL
END AS this_point
RETURN this {.name, point: this_point} as this
```

### Considerations
* We need to keep track of subqueries for projection.


## Create Element Where
> WIP