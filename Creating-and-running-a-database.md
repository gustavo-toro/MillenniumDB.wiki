<!-- markdownlint-disable MD024 -->
# Creating and running a database

In this page, we show an example of the basic usage of MillenniumDB. First, we need to build MillenniumDB as it is explained in [[Setup]].

If you are using Docker, see the page [[Docker]].

Some steps have different commands for each model, so make sure to be consistent.

## RDF Model

### 1. Create database

To create a MillenniumDB database, run this command:

```bash
build/Release/bin/mdb import data/example/rdf/cora/cora.ttl data/dbs/rdf/cora
```

This will create the database directory at `data/dbs/rdf/cora` containing all the data from `data/example/rdf/cora/cora.ttl`.

### 2. Start the server

After creating the database, the server can be started with the following command:

```bash
build/Release/bin/mdb server data/dbs/rdf/cora
```

### 3. Querying

For querying MillenniumDB you have the following alternatives:

- Directly from the web interface at <http://localhost:4321>

- Via HTTP request at <http://localhost:1234>. For example, if you want to execute a query with `curl`:

```bash
curl -H "Content-Type:application/sparql-query" -H "Accept:text/csv" \
    --data "SELECT * WHERE { ?s ?p ?o .} LIMIT 10" \
    -X POST http://localhost:1234/sparql
```

- Via [MillenniumDB Driver Javascript](https://github.com/MillenniumDB/MillenniumDB-driver-javascript)
- Via [MillenniumDB Driver Python](https://github.com/MillenniumDB/MillenniumDB-driver-python)

You can also run this script to pass a file containing a query.

```bash
echo "SELECT * WHERE { ?s ?p ?o . } LIMIT 10" > my_query.rq
bash scripts/query my_query.rq
```

## Quad Model

### 1. Create database

To create a MillenniumDB database, run this command:

```bash
build/Release/bin/mdb import data/example/qm/cora/cora.qm data/dbs/qm/cora
```

This will create the database directory at `data/dbs/qm/cora` containing all the data from `data/example/qm/cora/cora.qm`.

### 2. Start the server

After creating the database, the server can be started with the following command:

```bash
build/Release/bin/mdb server data/dbs/qm/cora
```

### 3. Querying

For querying MillenniumDB you have the following alternatives:

- Directly from the web interface at <http://localhost:4321>

- Via HTTP request at <http://localhost:1234>. We offer some helpful scripts for querying with HTTP requests at the `scripts/` directory. You can do this using `curl`:

```bash
curl -H "Accept:text/csv" \
    --data "MATCH (?from)-[?edge :?type]->(?to) RETURN * LIMIT 10" \
    -X POST http://localhost:1234
```

- Via [MillenniumDB Driver Javascript](https://github.com/MillenniumDB/MillenniumDB-driver-javascript)
- Via [MillenniumDB Driver Python](https://github.com/MillenniumDB/MillenniumDB-driver-python)

You can also run this script to pass a file containing a query.

```bash
echo "MATCH (?from)-[?edge :?type]->(?to) RETURN * LIMIT 10" > my_query.rq
bash scripts/query my_query.rq
```

## GQL

### 1. Create database

To create a database, run this command:

```bash
build/Release/bin/mdb import data/example/gql/posts/posts.gql data/dbs/gql/posts
```

### 2. Start the server

After creating the database, the server can be started with the following command:

```bash
build/Release/bin/mdb server data/dbs/gql/posts
```

### 3. Querying

For querying MillenniumDB you have the following alternatives:

- Directly from the web interface at <http://localhost:4321>

- Via HTTP request at <http://localhost:1234>. You can do this using `curl`:

```bash
curl -H "Accept:text/csv" \
    --data "MATCH (from)-[edge]->(to) RETURN * LIMIT 10" \
    -X POST http://localhost:1234
```

- Via [MillenniumDB Driver Javascript](https://github.com/MillenniumDB/MillenniumDB-driver-javascript)

You can also run this script to pass a file containing a query.

```bash
echo "MATCH (from)-[edge]->(to) RETURN * LIMIT 10" > my_query.rq
bash scripts/query my_query.rq
```
