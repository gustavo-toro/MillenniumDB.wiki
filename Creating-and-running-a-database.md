# Creating and running a database

This tutorial assumes that your current working directory is the root of this repository and you have already built MillenniumDB.

Some steps have different commands for each model and/or environment, so make sure to be consistent.

## 1. Create a database

For creating a MillenniumDB database, run one of the following commands:

```bash
# RDF
build/Release/bin/mdb import data/tutorial/rdf/cora.ttl data/tutorial/rdf/cora-db
```

```bash
# Quad Model
build/Release/bin/mdb import data/tutorial/quad_model/cora.qm data/tutorial/quad_model/cora-db
```

Or if you have built MillenniumDB via Docker:

```bash
# RDF
docker run --rm --volume "$PWD"/data:/data mdb \
    mdb import data/tutorial/rdf/cora.ttl data/tutorial/rdf/cora-db
```

```bash
# Quad Model
docker run --rm --volume "$PWD"/data:/data mdb \
    mdb import data/tutorial/quad_model/cora.qm data/tutorial/quad_model/cora-db
```

This will create the database directory at `data/tutorial/<chosen-model>/cora-db` containing all the data from `data/tutorial/<chosen-model>/cora.<chosen-ext>`.

## 2. Start the server

After creating the database, the server can be started with the following command:

```bash
# RDF
build/Release/bin/mdb server data/tutorial/rdf/cora-db
```

```bash
# Quad Model
build/Release/bin/mdb server data/tutorial/quad_model/cora-db
```

Or if you have built MillenniumDB via Docker:

```bash
# RDF
docker run --rm --volume "$PWD"/data:/data -p 1234:1234 -p 4321:4321 mdb \
    mdb server /data/tutorial/rdf/cora-db
```

```bash
# Quad Model
docker run --rm --volume "$PWD"/data:/data -p 1234:1234 -p 4321:4321 mdb \
    mdb server /data/tutorial/quad_model/cora-db
```

After the server starts, go to <http://localhost:4321>, which is the default endpoint for the web interface.

## 3. Querying

For querying MillenniumDB you have the following alternatives:

- Directly from the web interface at <http://localhost:4321>

- Via HTTP request at <http://localhost:1234>. We offer some helful scripts for querying with HTTP requests at the `scripts/` directory. For example, if you want to execute a query with `curl`:

```bash
# SPARQL query
curl -H "Content-Type:application/sparql-query" -H "Accept:text/csv" \
    --data "SELECT * WHERE { ?s ?p ?o .} LIMIT 10" \
    -X POST http://localhost:1234/sparql
```

```bash
# MQL query
curl -H "Accept:text/csv" \
    --data "MATCH (?from)-[?edge :?type]->(?to) RETURN * LIMIT 10" \
    -X POST http://localhost:1234
```

- Via [MillenniumDB Driver Javascript](https://github.com/MillenniumDB/MillenniumDB-driver-javascript)
- Via [MillenniumDB Driver Python](https://github.com/MillenniumDB/MillenniumDB-driver-python)
