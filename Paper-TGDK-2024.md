# TGDK paper 2024 additional resources

## Example Queries

### A basic SPARQL query ([run](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+xsd%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0APREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0ASELECT+%3Ftitle+%3Fauthor+%3Fyear+WHERE+%7B%0A++%3Fpaper+dblp%3Atitle+%3Ftitle+.%0A++%3Fpaper+dblp%3AauthoredBy+%3Fauthor_id+.%0A++%3Fauthor_id+rdfs%3Alabel+%3Fauthor+.%0A++%3Fpaper+dblp%3AyearOfPublication+%3Fyear+.%0A++FILTER+%28%3Fyear+%3C%3D+%221940%22%5E%5Exsd%3AgYear%29%0A%7D%0AORDER+BY+DESC%28%3Fyear%29+ASC%28%3Ftitle%29&exec=true){:target="_blank"})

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