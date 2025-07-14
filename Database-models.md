
# Graph Models

We support three different graph models, each graph model has its corresponding query language (i.e. once you import an RDF graph, you must use SPARQL to query it, our property graph query language will not work in that graph).

## RDF Model

We can import RDF graphs in `.ttl`, `.n3` or `.nt` formats and we support most of  [SPARQL](https://www.w3.org/TR/sparql11-query/), with exceptions explained below.

### Currently Unsupported SPARQL Features

- Updates other that [INSERT DATA](https://www.w3.org/TR/2013/REC-sparql11-update-20130321/#insertData) and [DELETE DATA](https://www.w3.org/TR/2013/REC-sparql11-update-20130321/#deleteData)
- Named graphs
- The `FROM` clause
- The `GRAPH` keyword
- Regular expression flags other than `i`
- Property paths with Negated Property Sets

### Deviations from the SPARQL Specification

- Alternative property paths are not transformed into UNION.
- **Language tag** (`@`) handling is **case sensitive** for `JOIN`s and related operators, but in **expressions** it is **case insensitive**.
- We do **not** store the exact **lexical representation** of numeric datatypes, only the **numeric value**. For example, `"01"^^xsd:integer` and `"1"^^xsd:integer` are identical in MillenniumDB.
  - This implies that expressions that work with the lexical representation may result in a different value. For example `STR(1e0)` should be `"1e0"` according to the standard, but MillenniumDB will evaluate it as `"1.0E0"`.
- We do not differentiate between `"0"^^xsd:boolean` and `false` / `"false"^^xsd:boolean` or between `"1"^^xsd:boolean` and `true` / `"true"^^xsd:boolean`.
- Our implementation uses **ECMAScript** regular expressions, not **Perl** regular expressions.
- The regular path expression `?s :P* ?o` won't return all the nodes in the database that appears as a subject or object in some triple as the standard says. Instead it will only return the nodes that appears as a subject in a triple with predicate `:P`.

This is explained in more detail [here](../blob/dev/doc/sparql/sparql_deviations.md).

## Property Graph Model

The definition of the graph model and how to create a graph file is explained [here](../blob/dev/doc/quad_model/data_model.md). The query language is inspired on Cypher and its defined [here](../blob/dev/doc/quad_model/query_language.md).

## GQL

GQL (Graph Query Language) is a query language for [[property graphs|GQL Property graphs]].

GQL allows us to access the elements in the graph, filter and aggregate results. We can also insert new data and modify the existent data. As we are working with a property graph model, GQL can match subgraphs and paths in the graph database.

For example, a query looks like this.

```txt
MATCH (n1:Author)-[:Published]->(p:Book)
WHERE n1.name = "John Doe"
RETURN n1.name, book.title
LIMIT 50
```

This model is still in development. If you are interested, check out the [[GQL docs|GQL]].
