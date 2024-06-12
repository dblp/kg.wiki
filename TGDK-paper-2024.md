# TGDK paper 2024 additional resources

## Example Queries

### A basic SPARQL query

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
SELECT ?title ?author ?year WHERE {
  ?paper dblp:title ?title .
  ?paper dblp:authoredBy ?author_id .
  ?author_id rdfs:label ?author .
  ?paper dblp:yearOfPublication ?year .
  FILTER (?year <= "1940"^^xsd:gYear)
}
ORDER BY DESC(?year) ASC(?title)
```

### A more advanced SPARQL query

```sparql
Placehodler
```

### A federated query

```sparql
Placehodler
```

### Querying the dblp KG for citation data

```sparql
Placehodler
```