# dblp KG Tutorial

<img src="https://github.com/dblp/kg/blob/main/dblp-kg-sketch.png" width="557px" />

In this tutorial we would like to give dblp KG beginners a **guided tour** to find out what kind of data can be found in the knowledge graph. We encourage you to run the examples below, modify them to your liking on our live query server and try to develop your own queries. We are convinced that the best way to learn how to query a new knowledge graph is to start right away and play with it.

Be bold: Even if your query is too demanding for our server to compute a result, you can't really break anything.

## SPARQL Basics

> Hier eine Liste an Links zu allgemeinen SPARQL Tutorials? Welche? Selbst eines zu schreiben wäre IMO übertrieben. --MRA

<!--
SPARQL is the language used to query RDF triplestores. RDF data itself represents information in terms of "triple" statements, very much like simple "subject-predicate-object" sentences in English language. To take a sneak peek at a small number (100) of such triple statements in the dblp KG, try the following query:

```sparql
SELECT * WHERE {
  ?subject ?predicate ?object .
}
LIMIT 100
```
[Run this query](https://sparql.dblp.org/?query=SELECT+%2A+WHERE+%7B%0A++%3Fsubject+%3Fpredicate+%3Fobject+.%0A%7D%0ALIMIT+100&exec=true)

Here, `?subject ?predicate ?object` represent three variables forming a (completely general) statement. The dblp SPARQL query service stores more than a billion of triples matching that statements. Hence, we used `LIMIT 100` to limit ourselves to 100 (arbitrary) result lines.

SPARQL queries can be quite resource consuming. To challenge the memory restrictions of our query service, you might try the following example to (most likely) run to an out-of-memory error:

```sparql
SELECT * WHERE {
  ?subject ?predicate ?object .
}
```
[Run this query](https://sparql.dblp.org/?query=SELECT+%2A+WHERE+%7B%0A++%3Fsubject+%3Fpredicate+%3Fobject+.%0A%7D&exec=true)

Don't be intimidated when running into such an error. Many out-of-memory situations can be avoided by making use of the `LIMIT` statement, or by rephrasing complex queries into more efficient, equivalent queries.
-->

## Publications

## Creators

## Authorship relations

The backbone of the dblp KG models the authorship relation between publications and their creators, conveniently provided by the `dblp:createdBy` property. For example, if you know the DOI of a paper, you can retrieve their authors using the following query:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?author ?name WHERE {
  ?publ dblp:doi <https://doi.org/10.1007/978-3-540-76298-0_52> .
  ?publ dblp:createdBy ?author .  
  ?author rdfs:label ?name .  
}
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0ASELECT+%3Fauthor+%3Fname+WHERE+%7B%0A++%3Fpubl+dblp%3Adoi+%3Chttps%3A%2F%2Fdoi.org%2F10.1007%2F978-3-540-76298-0_52%3E+.%0A++%3Fpubl+dblp%3AcreatedBy+%3Fauthor+.++%0A++%3Fauthor+rdfs%3Alabel+%3Fname+.++%0A%7D&exec=true)

Conversely, you can retrieve all publications created by a given creator, identified by, say, their ORCID:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?publ ?title ?year WHERE {
  ?pers dblp:orcid <https://orcid.org/0000-0003-2367-0237> .
  ?publ dblp:createdBy ?pers .  
  ?publ dblp:title ?title .  
  ?publ dblp:yearOfPublication ?year .  
}
ORDER BY DESC(?year)
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fpubl+%3Ftitle+%3Fyear+WHERE+%7B%0A++%3Fpers+dblp%3Aorcid+%3Chttps%3A%2F%2Forcid.org%2F0000-0003-2367-0237%3E+.%0A++%3Fpubl+dblp%3AcreatedBy+%3Fpers+.++%0A++%3Fpubl+dblp%3Atitle+%3Ftitle+.++%0A++%3Fpubl+dblp%3AyearOfPublication+%3Fyear+.++%0A%7D%0AORDER+BY+DESC%28%3Fyear%29&exec=true)

In dblp, creators may be linked to a publication either in their role as an author, or in their role as an editor. The dblp KG redundantly provides two additional sub-properties of `dblp:createdBy` in order to distinguish between those two roles if desired, namely `dblp:authoredBy` and `dblp:editedBy`:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?publ ?rel ?pers WHERE {
  ?pers dblp:orcid <https://orcid.org/0000-0003-2367-0237> .
  VALUES ?rel { dblp:createdBy dblp:authoredBy dblp:editedBy }
  ?publ ?rel ?pers .  
}
ORDER BY ?publ ?rel
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fpubl+%3Frel+%3Fpers+WHERE+%7B%0A++%3Fpers+dblp%3Aorcid+%3Chttps%3A%2F%2Forcid.org%2F0000-0003-2367-0237%3E+.%0A++VALUES+%3Frel+%7B+dblp%3AcreatedBy+dblp%3AauthoredBy+dblp%3AeditedBy+%7D%0A++%3Fpubl+%3Frel+%3Fpers+.++%0A%7D%0AORDER+BY+%3Fpubl+%3Frel&exec=true)

## Signatures

The `dblp:createdBy` property and its sub-properties are intended for convenient use if only the simple authorship relation between publications and creators is relevant. However, in many cases, metadata about that authorship relation might be required. To this end, the dblp KG containes `dblp:Signature` entities to provide more context to this otherwise simple link. Signatures are linked to publications using the `dblp:hasSignature` property. To distinguish between the roles of an editor and an author, the two signature sub-classes `dblp:AuthorSignature` and `dblp:EditorSignature` are used:

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?publ ?type WHERE {
  ?pers dblp:orcid <https://orcid.org/0000-0003-2367-0237> .
  ?sig dblp:signatureCreator ?pers .
  ?sig dblp:signaturePublication ?publ .
  ?sig rdf:type ?type . 
}
ORDER BY ?publ ?type
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0APREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fpubl+%3Ftype+WHERE+%7B%0A++%3Fpers+dblp%3Aorcid+%3Chttps%3A%2F%2Forcid.org%2F0000-0003-2367-0237%3E+.%0A++%3Fsig+dblp%3AsignatureCreator+%3Fpers+.%0A++%3Fsig+dblp%3AsignaturePublication+%3Fpubl+.%0A++%3Fsig+rdf%3Atype+%3Ftype+.+%0A%7D%0AORDER+BY+%3Fpubl+%3Ftype&exec=true)

Beside linking publications and their creators, signature entities may link to an ORCID IRI that has been stated in the publication's metadata (`dblp:signatureOrcid`), and provides the relative position of a publication's creator in the complete creator list (`dblp:signatureOrdinal`). 

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?nr ?name ?orcid WHERE {
  ?publ dblp:doi <https://doi.org/10.1007/978-3-540-76298-0_52> .
  ?publ dblp:hasSignature ?sig .
  ?sig dblp:signatureOrdinal ?nr .
  ?sig dblp:signatureDblpName ?name .
  OPTIONAL { ?sig dblp:signatureOrcid ?orcid . }  
}
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fnr+%3Fname+%3Forcid+WHERE+%7B%0A++%3Fpubl+dblp%3Adoi+%3Chttps%3A%2F%2Fdoi.org%2F10.1007%2F978-3-540-76298-0_52%3E+.%0A++%3Fpubl+dblp%3AhasSignature+%3Fsig+.%0A++%3Fsig+dblp%3AsignatureOrdinal+%3Fnr+.%0A++%3Fsig+dblp%3AsignatureDblpName+%3Fname+.%0A++OPTIONAL+%7B+%3Fsig+dblp%3AsignatureOrcid+%3Forcid+.+%7D++%0A%7D&exec=true)

In future iterations of the dblp KG, we aim to provide additional context via the signature entities, such as the affiliation information provided in the publication.

## Streams

## Identifiers

## Version relations

## Further Reading

* https://www.w3.org/2009/sparql/wiki/Main_Page
* https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial
* https://kgbook.org/