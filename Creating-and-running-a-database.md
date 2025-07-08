<!-- markdownlint-disable MD024 -->
# Creating and running a database

In this page, we show an example of the basic usage of MillenniumDB. First, we need to build MillenniumDB as it is explained in [[Setup]].

If you are using Docker, see the page [[Docker]].

Some steps have different commands for each model, so make sure to be consistent.

## RDF Model

### 1. Create database

To create a MillenniumDB database, run this command:

```bash
build/Release/bin/mdb import data/tutorial/rdf/cora.ttl data/tutorial/rdf/cora-db
```

This will create the database directory at `data/tutorial/rdf/cora-db` containing all the data from `data/tutorial/rdf/cora.ttl`.

### 2. Start the server

After creating the database, the server can be started with the following command:

```bash
build/Release/bin/mdb server data/tutorial/rdf/cora-db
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
echo "SELECT * WHERE { ?s ?p ?o .} LIMIT 10" > my_query.rq
./scrips/query my_query.rq
```

## MQL Model

### 1. Create database

To create a MillenniumDB database, run this command:

```bash
build/Release/bin/mdb import data/tutorial/quad_model/cora.qm data/tutorial/quad_model/cora-db
```

This will create the database directory at `data/tutorial/quad_model/cora-db` containing all the data from `data/tutorial/quad_model/cora.qm`.

### 2. Start the server

After creating the database, the server can be started with the following command:

```bash
build/Release/bin/mdb server data/tutorial/quad_model/cora-db
```

### 3. Querying

For querying MillenniumDB you have the following alternatives:

- Directly from the web interface at <http://localhost:4321>

- Via HTTP request at <http://localhost:1234>. We offer some helful scripts for querying with HTTP requests at the `scripts/` directory. You can do this using `curl`:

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
./scrips/query my_query.rq
```

## GQL

### 1. Create database

To create a database, run this command:

```bash
build/Release/bin/mdb import data/examples/gql/posts/posts.gql data/examples/dbs/posts
```

### 2. Start the server

After creating the database, the server can be started with the following command:

```bash
build/Release/bin/mdb server data/examples/dbs/posts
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
./scrips/query my_query.rq
```
