# TGDK paper 2024 additional resources

## Statistics Queries
The following queries are used in the TGDK Paper to create the key statistics about the dblp knowledge graph in section 2.2. 

### Count of the main dblp type entities

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX datacite: <http://purl.org/spar/datacite/>
SELECT ?type ?count (?count/?total * 100 as ?percentage) WHERE {
  {
    SELECT ?type (COUNT(?subject) as ?count) WHERE {
      VALUES ?type { dblp:Publication dblp:Creator dblp:Signature dblp:VersionRelation datacite:Identifier dblp:Stream} .
      ?subject rdf:type ?type .
    }
    GROUP BY ?type 
  }
  {
    SELECT (COUNT(?subject) as ?total) WHERE {
      VALUES ?type { dblp:Publication dblp:Creator dblp:Signature dblp:VersionRelation datacite:Identifier dblp:Stream} .
      ?subject rdf:type ?type .
    }
  }
}
ORDER BY DESC(?count)
```

[Run this query](https://sparql.dblp.org/?query=PREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0APREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+datacite%3A+%3Chttp%3A%2F%2Fpurl.org%2Fspar%2Fdatacite%2F%3E%0ASELECT+%3Ftype+%3Fcount+%28%3Fcount%2F%3Ftotal+%2A+100+as+%3Fpercentage%29+WHERE+%7B%0A++%7B%0A++++SELECT+%3Ftype+%28COUNT%28%3Fsubject%29+as+%3Fcount%29+WHERE+%7B%0A++++++VALUES+%3Ftype+%7B+dblp%3APublication+dblp%3ACreator+dblp%3ASignature+dblp%3AVersionRelation+datacite%3AIdentifier+dblp%3AStream%7D+.%0A++++++%3Fsubject+rdf%3Atype+%3Ftype+.%0A++++%7D%0A++++GROUP+BY+%3Ftype+%0A++%7D%0A++%7B%0A++++SELECT+%28COUNT%28%3Fsubject%29+as+%3Ftotal%29+WHERE+%7B%0A++++++VALUES+%3Ftype+%7B+dblp%3APublication+dblp%3ACreator+dblp%3ASignature+dblp%3AVersionRelation+datacite%3AIdentifier+dblp%3AStream%7D+.%0A++++++%3Fsubject+rdf%3Atype+%3Ftype+.%0A++++%7D%0A++%7D%0A%7D%0AORDER+BY+DESC%28%3Fcount%29&exec=true)

### Count of the publication subtype entities

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?type ?count (?count/?total*100 as ?percentage) WHERE {
  {
    SELECT ?type (COUNT(?subject) as ?count) WHERE {
      ?type rdfs:subClassOf dblp:Publication . 
      ?subject rdf:type ?type .
    }
    GROUP BY ?type 
  }
  {
    SELECT (COUNT(?subject) as ?total) WHERE {
      ?type rdfs:subClassOf dblp:Publication . 
      ?subject rdf:type ?type .
    }
  
  }
}
ORDER BY DESC(?count) 
```

[Run this query](https://sparql.dblp.org/?query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0APREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Ftype+%3Fcount+%28%3Fcount%2F%3Ftotal%2A100+as+%3Fpercentage%29+WHERE+%7B%0A++%7B%0A++++SELECT+%3Ftype+%28COUNT%28%3Fsubject%29+as+%3Fcount%29+WHERE+%7B%0A++++++%3Ftype+rdfs%3AsubClassOf+dblp%3APublication+.+%0A++++++%3Fsubject+rdf%3Atype+%3Ftype+.%0A++++%7D%0A++++GROUP+BY+%3Ftype+%0A++%7D%0A++%7B%0A++++SELECT+%28COUNT%28%3Fsubject%29+as+%3Ftotal%29+WHERE+%7B%0A++++++%3Ftype+rdfs%3AsubClassOf+dblp%3APublication+.+%0A++++++%3Fsubject+rdf%3Atype+%3Ftype+.%0A++++%7D%0A++%0A++%7D%0A%7D%0AORDER+BY+DESC%28%3Fcount%29+%0A&exec=true)

### Count of the creator subtype entities

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?type ?count (?count/?total*100 as ?percentage) WHERE {
  {
    SELECT ?type (COUNT(?subject) as ?count) WHERE {
      ?type rdfs:subClassOf dblp:Creator . 
      ?subject rdf:type ?type .
    }
	GROUP BY ?type 
  }
  {
    SELECT (COUNT(?subject) as ?total) WHERE {
      ?type rdfs:subClassOf dblp:Creator . 
      ?subject rdf:type ?type .
    }
  }
}
ORDER BY DESC(?count) 
```

[Run this query](https://sparql.dblp.org/?query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0APREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Ftype+%3Fcount+%28%3Fcount%2F%3Ftotal%2A100+as+%3Fpercentage%29+WHERE+%7B%0A++%7B%0A++++SELECT+%3Ftype+%28COUNT%28%3Fsubject%29+as+%3Fcount%29+WHERE+%7B%0A++++++%3Ftype+rdfs%3AsubClassOf+dblp%3ACreator+.+%0A++++++%3Fsubject+rdf%3Atype+%3Ftype+.%0A++++%7D%0A%09GROUP+BY+%3Ftype+%0A++%7D%0A++%7B%0A++++SELECT+%28COUNT%28%3Fsubject%29+as+%3Ftotal%29+WHERE+%7B%0A++++++%3Ftype+rdfs%3AsubClassOf+dblp%3ACreator+.+%0A++++++%3Fsubject+rdf%3Atype+%3Ftype+.%0A++++%7D%0A++%7D%0A%7D%0AORDER+BY+DESC%28%3Fcount%29+&exec=true)

### Count of the stream subtype entities

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?type ?count (?count/?total*100 as ?percentage) WHERE {
  {
    SELECT ?type (COUNT(?subject) as ?count) WHERE {
      ?type rdfs:subClassOf dblp:Stream . 
      ?subject rdf:type ?type .
    }
    GROUP BY ?type 
  }
  {
    SELECT (COUNT(?subject) as ?total) WHERE {
      ?type rdfs:subClassOf dblp:Stream . 
      ?subject rdf:type ?type .
    }
  }

}
ORDER BY DESC(?count) 
```

[Run this query](https://sparql.dblp.org/?query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0APREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Ftype+%3Fcount+%28%3Fcount%2F%3Ftotal%2A100+as+%3Fpercentage%29+WHERE+%7B%0A++%7B%0A++++SELECT+%3Ftype+%28COUNT%28%3Fsubject%29+as+%3Fcount%29+WHERE+%7B%0A++++++%3Ftype+rdfs%3AsubClassOf+dblp%3AStream+.+%0A++++++%3Fsubject+rdf%3Atype+%3Ftype+.%0A++++%7D%0A++++GROUP+BY+%3Ftype+%0A++%7D%0A++%7B%0A++++SELECT+%28COUNT%28%3Fsubject%29+as+%3Ftotal%29+WHERE+%7B%0A++++++%3Ftype+rdfs%3AsubClassOf+dblp%3AStream+.+%0A++++++%3Fsubject+rdf%3Atype+%3Ftype+.%0A++++%7D%0A++%7D%0A%0A%7D%0AORDER+BY+DESC%28%3Fcount%29+%0A&exec=true)

### Count of the external identifier entities by type

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX datacite: <http://purl.org/spar/datacite/>
SELECT ?scheme ?count (?count/?total*100 as ?percentage) WHERE {
  {
    SELECT ?scheme (COUNT(?subject) as ?count) WHERE {
      ?subject datacite:usesIdentifierScheme ?scheme .
      FILTER (?scheme != datacite:dblp-record ) . 
      FILTER (?scheme != datacite:dblp ) .
      FILTER (?scheme != datacite:dblp-stream ) .
    }
    GROUP BY ?scheme
  }
  {
    SELECT (COUNT(?subject) as ?total) WHERE {
      ?subject datacite:usesIdentifierScheme ?scheme .
      FILTER (?scheme != datacite:dblp-record ) . 
      FILTER (?scheme != datacite:dblp ) .
      FILTER (?scheme != datacite:dblp-stream ) .
    }
  }
}
ORDER BY DESC(?count) 
```

[Run this query](https://sparql.dblp.org/?query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0APREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+datacite%3A+%3Chttp%3A%2F%2Fpurl.org%2Fspar%2Fdatacite%2F%3E%0ASELECT+%3Fscheme+%3Fcount+%28%3Fcount%2F%3Ftotal%2A100+as+%3Fpercentage%29+WHERE+%7B%0A++%7B%0A++++SELECT+%3Fscheme+%28COUNT%28%3Fsubject%29+as+%3Fcount%29+WHERE+%7B%0A++++++%3Fsubject+datacite%3AusesIdentifierScheme+%3Fscheme+.%0A++++++FILTER+%28%3Fscheme+%21%3D+datacite%3Adblp-record+%29+.+%0A++++++FILTER+%28%3Fscheme+%21%3D+datacite%3Adblp+%29+.%0A++++++FILTER+%28%3Fscheme+%21%3D+datacite%3Adblp-stream+%29+.%0A++++%7D%0A++++GROUP+BY+%3Fscheme%0A++%7D%0A++%7B%0A++++SELECT+%28COUNT%28%3Fsubject%29+as+%3Ftotal%29+WHERE+%7B%0A++++++%3Fsubject+datacite%3AusesIdentifierScheme+%3Fscheme+.%0A++++++FILTER+%28%3Fscheme+%21%3D+datacite%3Adblp-record+%29+.+%0A++++++FILTER+%28%3Fscheme+%21%3D+datacite%3Adblp+%29+.%0A++++++FILTER+%28%3Fscheme+%21%3D+datacite%3Adblp-stream+%29+.%0A++++%7D%0A++%7D%0A%7D%0AORDER+BY+DESC%28%3Fcount%29+%0A&exec=true)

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

[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+xsd%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0APREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0ASELECT+%3Ftitle+%3Fauthor+%3Fyear+WHERE+%7B%0A++%3Fpaper+dblp%3Atitle+%3Ftitle+.%0A++%3Fpaper+dblp%3AauthoredBy+%3Fauthor_id+.%0A++%3Fauthor_id+rdfs%3Alabel+%3Fauthor+.%0A++%3Fpaper+dblp%3AyearOfPublication+%3Fyear+.%0A++FILTER+%28%3Fyear+%3C%3D+%221940%22%5E%5Exsd%3AgYear%29%0A%7D%0AORDER+BY+DESC%28%3Fyear%29+ASC%28%3Ftitle%29&exec=true)

### A more advanced SPARQL query

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
SELECT ?paper (COUNT(?signature) AS ?num_authors) (COUNT(?orcid) AS ?num_orcid)
              (ROUND(100 * ?num_orcid / ?num_authors) AS ?perc) WHERE {
  ?paper dblp:publishedInStream <https://dblp.org/streams/conf/stoc> .
  ?paper dblp:yearOfEvent "2018"^^xsd:gYear .
  ?paper dblp:hasSignature ?signature .
  OPTIONAL { ?signature dblp:signatureOrcid ?orcid }
}
GROUP BY ?paper
ORDER BY DESC(?perc)
```

[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+xsd%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0ASELECT+%3Fpaper+%28COUNT%28%3Fsignature%29+AS+%3Fnum_authors%29+%28COUNT%28%3Forcid%29+AS+%3Fnum_orcid%29%0A++++++++++++++%28ROUND%28100+%2A+%3Fnum_orcid+%2F+%3Fnum_authors%29+AS+%3Fperc%29+WHERE+%7B%0A++%3Fpaper+dblp%3ApublishedInStream+%3Chttps%3A%2F%2Fdblp.org%2Fstreams%2Fconf%2Fstoc%3E+.%0A++%3Fpaper+dblp%3AyearOfEvent+%222018%22%5E%5Exsd%3AgYear+.%0A++%3Fpaper+dblp%3AhasSignature+%3Fsignature+.%0A++OPTIONAL+%7B+%3Fsignature+dblp%3AsignatureOrcid+%3Forcid+%7D%0A%7D%0AGROUP+BY+%3Fpaper%0AORDER+BY+DESC%28%3Fperc%29&exec=true)

### A federated query

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?author_dblp ?author_name ?num_papers ?location WHERE {
  { SELECT ?author_dblp (COUNT(?paper) AS ?num_papers) WHERE {
    ?paper dblp:authoredBy ?author_dblp .
    ?paper dblp:publishedInStream <https://dblp.org/streams/conf/sigir> .
  } GROUP BY ?author_dblp }
  ?author_dblp dblp:primaryCreatorName ?author_name .
  ?author_dblp dblp:wikidata ?person_wd .
  SERVICE <https://query.wikidata.org/sparql> {
    # ?person_wd wdt:P2456 [] .
    ?person_wd wdt:P19 ?place_of_birth .
    ?place_of_birth wdt:P625 ?location .
  }
}
ORDER BY DESC(?num_papers)
```

[Run this query](https://sparql.dblp.org/?query=PREFIX+wdt%3A+%3Chttp%3A%2F%2Fwww.wikidata.org%2Fprop%2Fdirect%2F%3E%0APREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fauthor_dblp+%3Fauthor_name+%3Fnum_papers+%3Flocation+WHERE+%7B%0A++%7B+SELECT+%3Fauthor_dblp+%28COUNT%28%3Fpaper%29+AS+%3Fnum_papers%29+WHERE+%7B%0A++++%3Fpaper+dblp%3AauthoredBy+%3Fauthor_dblp+.%0A++++%3Fpaper+dblp%3ApublishedInStream+%3Chttps%3A%2F%2Fdblp.org%2Fstreams%2Fconf%2Fsigir%3E+.%0A++%7D+GROUP+BY+%3Fauthor_dblp+%7D%0A++%3Fauthor_dblp+dblp%3AprimaryCreatorName+%3Fauthor_name+.%0A++%3Fauthor_dblp+dblp%3Awikidata+%3Fperson_wd+.%0A++SERVICE+%3Chttps%3A%2F%2Fquery.wikidata.org%2Fsparql%3E+%7B%0A++++%23+%3Fperson_wd+wdt%3AP2456+%5B%5D+.%0A++++%3Fperson_wd+wdt%3AP19+%3Fplace_of_birth+.%0A++++%3Fplace_of_birth+wdt%3AP625+%3Flocation+.%0A++%7D%0A%7D%0AORDER+BY+DESC%28%3Fnum_papers%29&exec=true)



### Querying the dblp KG for citation data

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX cito: <http://purl.org/spar/cito/>
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT ?publ (COUNT(?cite) as ?count_cite) (SAMPLE(?label) as ?sample_label) WHERE {
  ?publ rdf:type dblp:Publication .
  ?publ dblp:authoredBy ?author .
  ?publ rdfs:label ?label .
  ?author dblp:creatorName "Donald E. Knuth" .
  ?publ dblp:omid ?omid .
  ?cite cito:hasCitedEntity ?omid .
}
GROUP BY ?publ
ORDER BY DESC(?count_cite)
```

[Run this query](https://sparql.dblp.org/?query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+cito%3A+%3Chttp%3A%2F%2Fpurl.org%2Fspar%2Fcito%2F%3E%0APREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0ASELECT+%3Fpubl+%28COUNT%28%3Fcite%29+as+%3Fcount_cite%29+%28SAMPLE%28%3Flabel%29+as+%3Fsample_label%29+WHERE+%7B%0A++%3Fpubl+rdf%3Atype+dblp%3APublication+.%0A++%3Fpubl+dblp%3AauthoredBy+%3Fauthor+.%0A++%3Fpubl+rdfs%3Alabel+%3Flabel+.%0A++%3Fauthor+dblp%3AcreatorName+%22Donald+E.+Knuth%22+.%0A++%3Fpubl+dblp%3Aomid+%3Fomid+.%0A++%3Fcite+cito%3AhasCitedEntity+%3Fomid+.%0A%7D%0AGROUP+BY+%3Fpubl%0AORDER+BY+DESC%28%3Fcount_cite%29&exec=true)

## Performance Queries

### All papers published in SIGIR

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?paper ?title ?year WHERE {
  ?paper dblp:title ?title .
  ?paper dblp:publishedIn "SIGIR" .
  ?paper dblp:yearOfPublication ?year
}
ORDER BY DESC(?year)
```

[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fpaper+%3Ftitle+%3Fyear+WHERE+%7B%0A++%3Fpaper+dblp%3Atitle+%3Ftitle+.%0A++%3Fpaper+dblp%3ApublishedIn+%22SIGIR%22+.%0A++%3Fpaper+dblp%3AyearOfPublication+%3Fyear%0A%7D%0AORDER+BY+DESC%28%3Fyear%29&exec=true)

### Number of papers by venue

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?venue (COUNT(?paper) as ?count) WHERE {
  ?paper dblp:publishedIn ?venue .
}
GROUP BY ?venue
ORDER BY DESC(?count)
```

[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fvenue+%28COUNT%28%3Fpaper%29+as+%3Fcount%29+WHERE+%7B%0A++%3Fpaper+dblp%3ApublishedIn+%3Fvenue+.%0A%7D%0AGROUP+BY+%3Fvenue%0AORDER+BY+DESC%28%3Fcount%29&exec=true)

### Author names matching REGEX

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?author ?author_label ?count WHERE {
  { SELECT ?author ?author_label (COUNT(?paper) as ?count) WHERE {
    ?paper dblp:authoredBy ?author .
    ?paper dblp:publishedIn "SIGIR" .
    ?author rdfs:label ?author_label .
  } GROUP BY ?author ?author_label }
  FILTER REGEX(STR(?author_label), "M.*D.*", "i")
}
ORDER BY DESC(?count)
```

[Run this query](https://sparql.dblp.org/?query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fauthor+%3Fauthor_label+%3Fcount+WHERE+%7B%0A++%7B+SELECT+%3Fauthor+%3Fauthor_label+%28COUNT%28%3Fpaper%29+as+%3Fcount%29+WHERE+%7B%0A++++%3Fpaper+dblp%3AauthoredBy+%3Fauthor+.%0A++++%3Fpaper+dblp%3ApublishedIn+%22SIGIR%22+.%0A++++%3Fauthor+rdfs%3Alabel+%3Fauthor_label+.%0A++%7D+GROUP+BY+%3Fauthor+%3Fauthor_label+%7D%0A++FILTER+REGEX%28STR%28%3Fauthor_label%29%2C+%22M.%2AD.%2A%22%2C+%22i%22%29%0A%7D%0AORDER+BY+DESC%28%3Fcount%29&exec=true)

### All papers in DBLP until 1940 

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
SELECT ?title ?author ?author_label ?year WHERE {
  ?paper dblp:title ?title .
  ?paper dblp:authoredBy ?author .
  ?paper dblp:yearOfPublication ?year .
  ?author rdfs:label ?author_label .
  FILTER (?year <= "1940"^^xsd:gYear)
}
ORDER BY ASC(?year) ASC(?title)
```

[Run this query](https://sparql.dblp.org/?query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+xsd%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0ASELECT+%3Ftitle+%3Fauthor+%3Fauthor_label+%3Fyear+WHERE+%7B%0A++%3Fpaper+dblp%3Atitle+%3Ftitle+.%0A++%3Fpaper+dblp%3AauthoredBy+%3Fauthor+.%0A++%3Fpaper+dblp%3AyearOfPublication+%3Fyear+.%0A++%3Fauthor+rdfs%3Alabel+%3Fauthor_label+.%0A++FILTER+%28%3Fyear+%3C%3D+%221940%22%5E%5Exsd%3AgYear%29%0A%7D%0AORDER+BY+ASC%28%3Fyear%29+ASC%28%3Ftitle%29&exec=true)

### All papers with their title

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?paper ?title WHERE {
  ?paper dblp:title ?title .
}
```

[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fpaper+%3Ftitle+WHERE+%7B%0A++%3Fpaper+dblp%3Atitle+%3Ftitle+.%0A%7D&exec=true)

### All predicates ordered by size

```sparql
SELECT ?predicate (COUNT(?subject) as ?count) WHERE {
  ?subject ?predicate ?object
}
GROUP BY ?predicate 
ORDER BY DESC(?count)
```

[Run this query](https://sparql.dblp.org/?query=SELECT+%3Fpredicate+%28COUNT%28%3Fsubject%29+as+%3Fcount%29+WHERE+%7B%0A++%3Fsubject+%3Fpredicate+%3Fobject%0A%7D%0AGROUP+BY+%3Fpredicate+%0AORDER+BY+DESC%28%3Fcount%29&exec=true)