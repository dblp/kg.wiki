# A guided tour of the dblp KG

<img src="https://github.com/dblp/kg/blob/main/dblp-kg-sketch.png" width="557px" />

With this tutorial we would like to give dblp KG beginners a "guided tour" to help them find out what kind of data can be found in the knowledge graph. We encourage you to run the examples below, modify them to your liking on our live query server and try to develop your own queries. We are convinced that the best way to learn how to query a new knowledge graph is to get right into it and play with it.

Be bold! Even if your query is too demanding for our server to compute a result, you can't really break anything.

## SPARQL basics

We cannot provide a general tutorial on the SPARQL query language here, but we refer the reader to the following resources to get started:

* https://www.slideshare.net/slideshow/sparql-cheat-sheet/1589776
* https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial
* https://jena.apache.org/tutorials/sparql.html
* https://sparql.dev/
* https://graphdb.ontotext.com/documentation/11.5/sparql.html
* https://www.w3.org/TR/sparql11-query/

## Publications

Publications in the dblp KG are realized as entities of class `dblp:Publication`. These entities carry a number of bibliographic metadata items like `dblp:title`, `dblp:numberOfCreators`, `dblp:pagination`, `yearOfPublication`, `dblp:bibtexType`, or a URL pointing to the paper in the web via `dblp:documentPage`. Whenever known, publications are also linked with persistently and uniquely identifying IRI's like `dblp:doi`, `dblp:isbn`, and `dblp:wikidata`. For example, if you know the DOI of a paper, you can obtain the statements about it using the following query:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?publ ?pred ?object  WHERE {
  ?publ dblp:doi <https://doi.org/10.1007/978-3-540-76298-0_52> .
  ?publ ?pred ?object .  
}
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fpubl+%3Fpred+%3Fobject++WHERE+%7B%0A++%3Fpubl+dblp%3Adoi+%3Chttps%3A%2F%2Fdoi.org%2F10.1007%2F978-3-540-76298-0_52%3E+.%0A++%3Fpubl+%3Fpred+%3Fobject+.++%0A%7D)

**&#9888; An important note on DOIs in the dblp KG:** dblp is _not_ a DOI registry. That is, we do not have universal knowledge of all DOIs registered at crossref.org, datacite.org, or any other registry. Instead, we only have knowledge the DOIs that have been communicated as part of the metadata packages from the publishers or otherwise derived from the web. Statements like `?publ dblp:doi ?doi_iri` do only exist for DOIs that are explicitly stored in the dblp dataset. In the absence of a DOI in dblp, you may of course always use the internal dblp key IRI to identify a publication in dblp:

```sparql
SELECT ?publ ?pred ?object  WHERE {
  BIND( <https://dblp.org/rec/conf/semweb/AuerBKLCI07> as ?publ )
  ?publ ?pred ?object .  
}
```
[Run this query](https://sparql.dblp.org/?query=SELECT+%3Fpubl+%3Fpred+%3Fobject++WHERE+%7B%0A++BIND%28+%3Chttps%3A%2F%2Fdblp.org%2Frec%2Fconf%2Fsemweb%2FAuerBKLCI07%3E+as+%3Fpubl+%29%0A++%3Fpubl+%3Fpred+%3Fobject+.++%0A%7D)

Each publication is also redundantly an entity of a sub-class of `dblp:Publication`, according to the type classification scheme used on the dblp website. These sub-classes can be used when a more fine-grained selection of publications is required:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT ?type (COUNT(?type) AS ?count) WHERE {
  ?subject rdf:type dblp:Publication .
  ?subject rdf:type ?type .
  FILTER( ?type != dblp:Publication )
}
GROUP BY ?type
ORDER BY DESC(?count)
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0ASELECT+%3Ftype+%28COUNT%28%3Ftype%29+AS+%3Fcount%29+WHERE+%7B%0A++%3Fsubject+rdf%3Atype+dblp%3APublication+.%0A++%3Fsubject+rdf%3Atype+%3Ftype+.%0A++FILTER%28+%3Ftype+%21%3D+dblp%3APublication+%29%0A%7D%0AGROUP+BY+%3Ftype%0AORDER+BY+DESC%28%3Fcount%29)

## Creators

The authors and editors of publications in the dblp KG are realized as entities of class `dblp:Creator`. Creator entities carry metadata such as all alias names via `dblp:creatorName` or point to an academic homepage via `dblp:homepage`. Whenever known, creators are linked with persistently and uniquely identifying IRI's like `dblp:orcid` and `dblp:wikidata`. For example, if you know the ORCID of a creator, you can obtain its statements using the following query:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?pers ?pred ?object WHERE {
  ?pers dblp:orcid <https://orcid.org/0000-0003-2367-0237> .
  ?pers ?pred ?object .
}
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fpers+%3Fpred+%3Fobject+WHERE+%7B%0A++%3Fpers+dblp%3Aorcid+%3Chttps%3A%2F%2Forcid.org%2F0000-0003-2367-0237%3E+.%0A++%3Fpers+%3Fpred+%3Fobject+.%0A%7D)

**&#9888; An important note on ORCIDs in the dblp KG:** dblp is _not_ an ORCID registry. That is, we do not have universal knowledge of all ORCIDs registered at orcid.org. Instead, for persons in dblp, we only have knowledge of the ORCIDs that have been explicitly researched, verified and manually annotated to the `dblp:Creator` entity by the dblp editorial team. Hence, statements like `?pers dblp:orcid ?orcid_iri` do only exist for ORCIDs that are explicitly stored in that person's dblp person record. In the absence of a personalized ORCID entry, you may of course always use the internal dblp PID IRI to identify a creator in dblp:

```sparql
SELECT ?pers ?pred ?object WHERE {
  BIND( <https://dblp.org/pid/b/ChristianBizer> as ?pers )
  ?pers ?pred ?object .
}
```
[Run this query](https://sparql.dblp.org/?query=SELECT+%3Fpers+%3Fpred+%3Fobject+WHERE+%7B%0A++BIND%28+%3Chttps%3A%2F%2Fdblp.org%2Fpid%2Fb%2FChristianBizer%3E+as+%3Fpers+%29%0A++%3Fpers+%3Fpred+%3Fobject+.%0A%7D)

Each creator is also redundantly an entity of a sub-class of `dblp:Creator`. Most of the creator entities in dblp which model normal (human) authors and editors are entities of sub-class `dblp:Person`. If it is known that a given creator stands for a group or a consortium, we use sub-class `dblp:Group`. 

Creator entities that are rather unique to dblp's modelling are creators of sub-class `dblp:AmbiguousCreator`. While the dblp team works continuously to identify and disambiguate the "true authors" behind the plain character strings given in bibliographic metadata, this work often leaves a fair number of disambiguation cases unresolved, as the information at hand does not allow for a reliable decision. In this case, we assign an entity as of sub-class `dblp:AmbiguousCreator`. For all intents and purposes, such entities are used and referenced just like normal unambiguous creator entities, and they are linked using creator predicates in the usual way. However, when retrieved in complex queries, their ambiguous nature should be understood and results should be handled accordingly.

<!-- needs an interactive query to discuss dblp:AmbiguousCreator in more detail. ~MRA  -->

You can get a statistic of the different creator types used in the dblp KG with the following query:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT ?type (COUNT(?type) AS ?count) WHERE {
  ?subject rdf:type dblp:Creator .
  ?subject rdf:type ?type .
  FILTER( ?type != dblp:Creator )
}
GROUP BY ?type
ORDER BY DESC(?count)
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0ASELECT+%3Ftype+%28COUNT%28%3Ftype%29+AS+%3Fcount%29+WHERE+%7B%0A++%3Fsubject+rdf%3Atype+dblp%3ACreator+.%0A++%3Fsubject+rdf%3Atype+%3Ftype+.%0A++FILTER%28+%3Ftype+%21%3D+dblp%3ACreator+%29%0A%7D%0AGROUP+BY+%3Ftype%0AORDER+BY+DESC%28%3Fcount%29)

## Authorship relations

The modelling of the authorship relation between publications and their creators is the backbone of the dblp KG and it is conveniently provided by the `dblp:createdBy` property. Using the DOI of a paper, you can retrieve its authors using the following query:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?author ?name WHERE {
  ?publ dblp:doi <https://doi.org/10.1007/978-3-540-76298-0_52> .
  ?publ dblp:createdBy ?author .  
  ?author rdfs:label ?name .  
}
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0ASELECT+%3Fauthor+%3Fname+WHERE+%7B%0A++%3Fpubl+dblp%3Adoi+%3Chttps%3A%2F%2Fdoi.org%2F10.1007%2F978-3-540-76298-0_52%3E+.%0A++%3Fpubl+dblp%3AcreatedBy+%3Fauthor+.++%0A++%3Fauthor+rdfs%3Alabel+%3Fname+.++%0A%7D)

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
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fpubl+%3Ftitle+%3Fyear+WHERE+%7B%0A++%3Fpers+dblp%3Aorcid+%3Chttps%3A%2F%2Forcid.org%2F0000-0003-2367-0237%3E+.%0A++%3Fpubl+dblp%3AcreatedBy+%3Fpers+.++%0A++%3Fpubl+dblp%3Atitle+%3Ftitle+.++%0A++%3Fpubl+dblp%3AyearOfPublication+%3Fyear+.++%0A%7D%0AORDER+BY+DESC%28%3Fyear%29)

In dblp, creators may be linked to a publication either in their role as an author, or in their role as an editor. The dblp KG redundantly provides two additional sub-properties of `dblp:createdBy` in order to distinguish between those two roles, if desired, namely `dblp:authoredBy` and `dblp:editedBy`:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?publ ?rel ?pers WHERE {
  ?pers dblp:orcid <https://orcid.org/0000-0003-2367-0237> .
  VALUES ?rel { dblp:createdBy dblp:authoredBy dblp:editedBy }
  ?publ ?rel ?pers .  
}
ORDER BY ?publ ?rel
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fpubl+%3Frel+%3Fpers+WHERE+%7B%0A++%3Fpers+dblp%3Aorcid+%3Chttps%3A%2F%2Forcid.org%2F0000-0003-2367-0237%3E+.%0A++VALUES+%3Frel+%7B+dblp%3AcreatedBy+dblp%3AauthoredBy+dblp%3AeditedBy+%7D%0A++%3Fpubl+%3Frel+%3Fpers+.++%0A%7D%0AORDER+BY+%3Fpubl+%3Frel)

## Signatures

The `dblp:createdBy` property and its sub-properties are intended for convenient use if only the simple authorship relation between publications and creators is relevant. However, in many cases, further metadata about that authorship relation might be required. To this end, the dblp KG contains `dblp:Signature` entities to provide more context to this otherwise simple link. Signatures are linked to publications using the `dblp:hasSignature` property. To distinguish between the roles of an editor and an author, the two signature sub-classes `dblp:AuthorSignature` and `dblp:EditorSignature` are used:

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?publ ?pers ?type WHERE {
  ?pers dblp:orcid <https://orcid.org/0000-0003-2367-0237> .
  ?sig dblp:signatureCreator ?pers .
  ?sig dblp:signaturePublication ?publ .
  ?sig rdf:type ?type . 
}
ORDER BY ?publ ?type
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0APREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fpubl+%3Fpers+%3Ftype+WHERE+%7B%0A++%3Fpers+dblp%3Aorcid+%3Chttps%3A%2F%2Forcid.org%2F0000-0003-2367-0237%3E+.%0A++%3Fsig+dblp%3AsignatureCreator+%3Fpers+.%0A++%3Fsig+dblp%3AsignaturePublication+%3Fpubl+.%0A++%3Fsig+rdf%3Atype+%3Ftype+.+%0A%7D%0AORDER+BY+%3Fpubl+%3Ftype)

Besides linking publications and their creators, signature entities may link to an ORCID IRI that has been stated in the publication's metadata using `dblp:signatureOrcid` and provides the relative position of a publication's creator in the complete creator list using `dblp:signatureOrdinal`: 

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
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fnr+%3Fname+%3Forcid+WHERE+%7B%0A++%3Fpubl+dblp%3Adoi+%3Chttps%3A%2F%2Fdoi.org%2F10.1007%2F978-3-540-76298-0_52%3E+.%0A++%3Fpubl+dblp%3AhasSignature+%3Fsig+.%0A++%3Fsig+dblp%3AsignatureOrdinal+%3Fnr+.%0A++%3Fsig+dblp%3AsignatureDblpName+%3Fname+.%0A++OPTIONAL+%7B+%3Fsig+dblp%3AsignatureOrcid+%3Forcid+.+%7D++%0A%7D)

In future iterations of the dblp KG, we aim to provide additional context via the signature entities, such as the affiliation information provided in the publication.

## Citations

We do not collect and store citation information ourselves within the dblp computer science bibliography. Instead, we make use of the open citation data released by the marvelous folks at [OpenCitations](https://opencitations.net). Please be aware that while OpenCitations may be the best open collection of citation data available, it is still incomplete and numerous citation links may not be openly available. However, the corpus is making steady [progress to match the data provided by commercial services](https://opencitations.hypotheses.org/1420).

The OpenCitations data model uses `cito:Citation` entities from the [Citation Typing Ontology (CiTO)](http://purl.org/spar/cito) to represent a citation link. Each citation entity links both citing and a cited document using `cito:hasCitingEntity` and `cito:hasCitedEntity`. Those documents are identified by their OpenCitations Meta Identifier (OMID). A citation may also optionally provide a date for the citation (`cito:hasCitationCreationDate`) and the time that has passed between publications and citation of the cited document. For example, the following query retrieves the data for a single citation link from a known citation IRI:

```sparql
PREFIX cito: <http://purl.org/spar/cito/>
SELECT ?citation ?citing_omid ?cited_omid ?citation_date ?citation_timespan WHERE {
  BIND(<https://w3id.org/oc/index/ci/06503267503-06703780559> as ?citation)
  ?citation cito:hasCitingEntity ?citing_omid .
  ?citation cito:hasCitedEntity ?cited_omid .
  OPTIONAL { ?citation cito:hasCitationCreationDate ?citation_date . }
  OPTIONAL { ?citation cito:hasCitationTimeSpan ?citation_timespan . } 
}
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+cito%3A+%3Chttp%3A%2F%2Fpurl.org%2Fspar%2Fcito%2F%3E%0ASELECT+%3Fcitation+%3Fciting_omid+%3Fcited_omid+%3Fcitation_date+%3Fcitation_timespan+WHERE+%7B%0A++BIND%28%3Chttps%3A%2F%2Fw3id.org%2Foc%2Findex%2Fci%2F06503267503-06703780559%3E+as+%3Fcitation%29%0A++%3Fcitation+cito%3AhasCitingEntity+%3Fciting_omid+.%0A++%3Fcitation+cito%3AhasCitedEntity+%3Fcited_omid+.%0A++OPTIONAL+%7B+%3Fcitation+cito%3AhasCitationCreationDate+%3Fcitation_date+.+%7D%0A++OPTIONAL+%7B+%3Fcitation+cito%3AhasCitationTimeSpan+%3Fcitation_timespan+.+%7D+%0A%7D)

To allow for combined queries of dblp metadata and OpenCitations citation data, we link dblp publications to their OMID. You can obtain a full mapping from our SPARQL query service by means of the `dblp:omid` property:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX schema: <https://schema.org/>
SELECT ?dblp ?omid ?url WHERE {
  ?dblp dblp:omid ?omid .
  OPTIONAL { ?omid schema:url ?url . }
}
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+schema%3A+%3Chttps%3A%2F%2Fschema.org%2F%3E%0ASELECT+%3Fdblp+%3Fomid+%3Furl+WHERE+%7B%0A++%3Fdblp+dblp%3Aomid+%3Fomid+.%0A++OPTIONAL+%7B+%3Fomid+schema%3Aurl+%3Furl+.+%7D%0A%7D)

Please note that not all citing or cited papers (identified by an OMID) necessarily need to be indexed in dblp, as dblp remains solely focused on core computer science publications. Whenever possible, however, we try to specify an outgoing URL to the document using the `schema:url` property.

Using the linkage provided by OMID, you may perform citation analyses using our SPARQL query service. For example, if you know the DOI of a paper, you can request all papers citing it using the following query:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX cito: <http://purl.org/spar/cito/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX schema: <https://schema.org/>
SELECT ?citing_omid ?citing_publ ?citing_label ?citing_url WHERE {
  ?this_publ dblp:doi <https://doi.org/10.1007/978-3-540-76298-0_52> .
  ?this_publ dblp:omid ?this_omid .
  ?cite cito:hasCitedEntity ?this_omid .
  ?cite cito:hasCitingEntity ?citing_omid .  
  OPTIONAL {
    ?citing_publ dblp:omid ?citing_omid .
    ?citing_publ rdfs:label ?citing_label .
  }
  OPTIONAL { ?citing_omid schema:url ?citing_url . }
}
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+cito%3A+%3Chttp%3A%2F%2Fpurl.org%2Fspar%2Fcito%2F%3E%0APREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+schema%3A+%3Chttps%3A%2F%2Fschema.org%2F%3E%0ASELECT+%3Fciting_omid+%3Fciting_publ+%3Fciting_label+%3Fciting_url+WHERE+%7B%0A++%3Fthis_publ+dblp%3Adoi+%3Chttps%3A%2F%2Fdoi.org%2F10.1007%2F978-3-540-76298-0_52%3E+.%0A++%3Fthis_publ+dblp%3Aomid+%3Fthis_omid+.%0A++%3Fcite+cito%3AhasCitedEntity+%3Fthis_omid+.%0A++%3Fcite+cito%3AhasCitingEntity+%3Fciting_omid+.++%0A++OPTIONAL+%7B+%3Fciting_publ+dblp%3Aomid+%3Fciting_omid+.%0A++++%3Fciting_publ+rdfs%3Alabel+%3Fciting_label+.%0A+%7D%0A++OPTIONAL+%7B+%3Fciting_omid+schema%3Aurl+%3Fciting_url+.+%7D%0A%7D)

## Streams

In dblp, we use the term "stream" to refer to any journal, conference series, book series, or repository that acts as a regular source for publications. Such streams are modeled in the dblp KG as entities of class `dblp:Stream`. Streams carry metadata like alias and former tiles using `dblp:streamTitle`, or point to a stream's homepage via `dblp:webpage`. Stream entities are linked with persistently and uniquely identifying IRI's like `dblp:issn` and `dblp:wikidata`. For example, if you know the Wikidata Q of a stream, you can obtain its statements using the following query:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?stream ?pred ?object WHERE {
  ?stream dblp:wikidata <http://www.wikidata.org/entity/Q6053150> .
  ?stream ?pred ?object .  
}
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fstream+%3Fpred+%3Fobject+WHERE+%7B%0A++%3Fstream+dblp%3Awikidata+%3Chttp%3A%2F%2Fwww.wikidata.org%2Fentity%2FQ6053150%3E+.%0A++%3Fstream+%3Fpred+%3Fobject+.++%0A%7D%0A)

Each stream is also redundantly an entity of a sub-class of `dblp:Stream`. Specifically, `dblp:Journal` models periodically published journals, `dblp:Conference` models conference or workshop series, and `dblp:Series` models series of published volumes like monograph series and proceedings series. Only very recently, we expanded the dblp data model to also include the fourth, new sub-class `dblp:Repository` for sources of research data and artifacts. These sub-classes can be used when a selection of, say, "only journals" or "only conferences" is desired:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT ?type (COUNT(?type) AS ?count) WHERE {
  ?subject rdf:type dblp:Stream .
  ?subject rdf:type ?type .
  FILTER( ?type != dblp:Stream )
}
GROUP BY ?type
ORDER BY DESC(?count)
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0ASELECT+%3Ftype+%28COUNT%28%3Ftype%29+AS+%3Fcount%29+WHERE+%7B%0A++%3Fsubject+rdf%3Atype+dblp%3AStream+.%0A++%3Fsubject+rdf%3Atype+%3Ftype+.%0A++FILTER%28+%3Ftype+%21%3D+dblp%3AStream+%29%0A%7D%0AGROUP+BY+%3Ftype%0AORDER+BY+DESC%28%3Fcount%29)

Publications are linked to the streams they appeared in using the property `dblp:publishedInStream`. A single publication might be linked to multiple streams in that way. For example, a conference paper might be linked to both the stream of its conference event series as well as the stream of the book series that publishes the conference proceedings. As another example, a paper might be published in a joint proceedings volume of two or more conference series and, hence, be linked to two conference streams, as the following query shows:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?publ ?stream  WHERE {
  ?publ dblp:doi <https://doi.org/10.1007/978-3-540-76298-0_52> .
  ?publ dblp:publishedInStream ?stream .  
}
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fpubl+%3Fstream++WHERE+%7B%0A++%3Fpubl+dblp%3Adoi+%3Chttps%3A%2F%2Fdoi.org%2F10.1007%2F978-3-540-76298-0_52%3E+.%0A++%3Fpubl+dblp%3ApublishedInStream+%3Fstream+.++%0A%7D)

## Stream relations

We aim to model relationships between streams using the `dblp:relatedStream` property.

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
SELECT ?stream ?other_stream WHERE {
  ?stream dblp:wikidata <http://www.wikidata.org/entity/Q6053150> .
  ?stream dblp:relatedStream ?other_stream .  
}
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0ASELECT+%3Fstream+%3Fother_stream+WHERE+%7B%0A++%3Fstream+dblp%3Awikidata+%3Chttp%3A%2F%2Fwww.wikidata.org%2Fentity%2FQ6053150%3E+.%0A++%3Fstream+dblp%3ArelatedStream+%3Fother_stream+.++%0A%7D)

Again, we redundantly use sub-properties of `dblp:relatedStream` to model hierarchical relations (`dblp:subStream` and `dblp:superStream`) in cases of streams that take place or are published as part of another stream, and temporal relations (`dblp:predeccessorStream` and `dblp:successorStream`) in cases where streams merge with or are replaced by another stream:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT ?relation (COUNT(?relation) AS ?count) WHERE {
  VALUES ?relation { dblp:subStream dblp:superStream dblp:predeccessorStream dblp:successorStream } .
  ?subject rdf:type dblp:Stream .
  ?subject ?relation ?object .
}
GROUP BY ?relation
ORDER BY DESC(?count)
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0ASELECT+%3Frelation+%28COUNT%28%3Frelation%29+AS+%3Fcount%29+WHERE+%7B%0A++VALUES+%3Frelation+%7B+dblp%3AsubStream+dblp%3AsuperStream+dblp%3ApredeccessorStream+dblp%3AsuccessorStream+%7D+.%0A++%3Fsubject+rdf%3Atype+dblp%3AStream+.%0A++%3Fsubject+%3Frelation+%3Fobject+.%0A%7D%0AGROUP+BY+%3Frelation%0AORDER+BY+DESC%28%3Fcount%29)

Note that if the relation between two streams is unspecified, then only the `dblp:relatedStream` property is used.

## Identifiers

We link the entities in dblp to a wide array of external identifiers. While for convenience sake a small selection of central, persistent IDs (like `dblp:doi`, `dblp:orcid`, or `dblp:wikidata`) have their own dedicated property in the dblp KG, we reuse the more flexible `datacite:Identifier` entities from the [DataCite Ontology](http://purl.org/spar/datacite) in order to model arbitrary external identifiers like GoogleScholar user IDs, Twitter handles, or GND identifiers. We currently list more than 30 identifier schemes in dblp:

```sparql
PREFIX datacite: <http://purl.org/spar/datacite/>
SELECT ?scheme (COUNT(DISTINCT ?id) as ?count) WHERE {
  ?item datacite:hasIdentifier ?id .
  ?id datacite:usesIdentifierScheme ?scheme .
  FILTER (?scheme != datacite:dblp-record && ?scheme != datacite:dblp)
}
GROUP BY ?scheme
ORDER BY DESC(?count)
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+datacite%3A+%3Chttp%3A%2F%2Fpurl.org%2Fspar%2Fdatacite%2F%3E%0ASELECT+%3Fscheme+%28COUNT%28DISTINCT+%3Fid%29+as+%3Fcount%29+WHERE+%7B%0A++%3Fitem+datacite%3AhasIdentifier+%3Fid+.%0A++%3Fid+datacite%3AusesIdentifierScheme+%3Fscheme+.%0A++FILTER+%28%3Fscheme+%21%3D+datacite%3Adblp-record+%26%26+%3Fscheme+%21%3D+datacite%3Adblp%29%0A%7D%0AGROUP+BY+%3Fscheme%0AORDER+BY+DESC%28%3Fcount%29)

Please be aware that -- other than the convenience properties like `dblp:doi` or `dblp:orcid`, which directly link to IRIs representing their ID -- the `datacite:Identifier` entities link to string literals that specify the identifier:

```sparql
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX datacite: <http://purl.org/spar/datacite/>
PREFIX litre: <http://purl.org/spar/literal/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT ?id_type ?id_scheme ?id_value  WHERE {
  ?pers dblp:orcid <https://orcid.org/0000-0003-2367-0237> .
  ?pers datacite:hasIdentifier ?id .
  ?id rdf:type ?id_type .
  ?id datacite:usesIdentifierScheme ?id_scheme .
  ?id litre:hasLiteralValue ?id_value .
}
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+datacite%3A+%3Chttp%3A%2F%2Fpurl.org%2Fspar%2Fdatacite%2F%3E%0APREFIX+litre%3A+%3Chttp%3A%2F%2Fpurl.org%2Fspar%2Fliteral%2F%3E%0APREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0ASELECT+%3Fid_type+%3Fid_scheme+%3Fid_value++WHERE+%7B%0A++%3Fpers+dblp%3Aorcid+%3Chttps%3A%2F%2Forcid.org%2F0000-0003-2367-0237%3E+.%0A++%3Fpers+datacite%3AhasIdentifier+%3Fid+.%0A++%3Fid+rdf%3Atype+%3Fid_type+.%0A++%3Fid+datacite%3AusesIdentifierScheme+%3Fid_scheme+.%0A++%3Fid+litre%3AhasLiteralValue+%3Fid_value+.%0A%7D)

<!-- defer version relations to later when more records are available? ~~MRA

## Version relations

```sparql

```
[Run this query]()
-->

## Federated queries

While the dblp KG contains a rich set of bibliographic data, the full potential of linked semantic data is unleashed when it is combined with external data sources. Using SPARQL's `SERVICE` keyword, you can run federated queries that augments the information from the dblp KG with live data from remote endpoints like Wikidata, OpenAlex, or OpenAIRE.

**⚠ An important note about endpoint performance:** Federated queries depend on network communication between our server and the remote endpoint. This increases the risk of complicated queries timing out and yielding no results. To prevent this, aim to create your query such that the dataset with smaller, more specific results filters the broader dataset. This will lead to smaller intermediate result sets and increase your chances of a successful federated query.

### Example: Wikidata

For convenience, dblp entities are linked directly to corresponding Wikidata entitiess via the `dblp:wikidata` property whenever they are known to the editorial team. Vice versa, Wikidata links to dblp IDs using multiple properties, in particular:
* [property `wdt:P2456`](https://www.wikidata.org/wiki/Property:P2456) for dblp author IDs
* [property `wdt:P8978`](https://www.wikidata.org/wiki/Property:P8978) for dblp publication IDs
* [property `wdt:P8926`](https://www.wikidata.org/wiki/Property:P8926) for dblp venue IDs

The following query fetched the country of birth and the birth year from the live Wikidata endpoint.

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dblp: <https://dblp.org/rdf/schema#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
SELECT ?pers ?name ?country_of_birth ?birth_year WHERE {
  ?pers dblp:orcid <https://orcid.org/0000-0003-2367-0237> .
  ?pers rdfs:label ?name .
  ?pers dblp:wikidata ?wikidata_iri .
  SERVICE <https://qlever.dev/api/wikidata> {
    ?wikidata_iri wdt:P19/wdt:P17 ?country_iri .
    ?country_iri rdfs:label ?country_of_birth .
    FILTER (LANG(?country_of_birth) = "en")
    ?wikidata_iri wdt:P569 ?birth_date .
    BIND (YEAR(?birth_date) AS ?birth_year)
  }
}
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0APREFIX+dblp%3A+%3Chttps%3A%2F%2Fdblp.org%2Frdf%2Fschema%23%3E%0APREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+wdt%3A+%3Chttp%3A%2F%2Fwww.wikidata.org%2Fprop%2Fdirect%2F%3E%0APREFIX+xsd%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0ASELECT+%3Fpers+%3Fname+%3Fcountry_of_birth+%3Fbirth_year+WHERE+%7B%0A++%3Fpers+dblp%3Aorcid+%3Chttps%3A%2F%2Forcid.org%2F0000-0003-2367-0237%3E+.%0A++%3Fpers+rdfs%3Alabel+%3Fname+.%0A++%3Fpers+dblp%3Awikidata+%3Fwikidata_iri+.%0A++SERVICE+%3Chttps%3A%2F%2Fqlever.dev%2Fapi%2Fwikidata%3E+%7B%0A++++%3Fwikidata_iri+wdt%3AP19%2Fwdt%3AP17+%3Fcountry_iri+.%0A++++%3Fcountry_iri+rdfs%3Alabel+%3Fcountry_of_birth+.%0A++++FILTER+%28LANG%28%3Fcountry_of_birth%29+%3D+%22en%22%29%0A++++%3Fwikidata_iri+wdt%3AP569+%3Fbirth_date+.%0A++++BIND+%28YEAR%28%3Fbirth_date%29+AS+%3Fbirth_year%29%0A++%7D%0A%7D)

You can also use federated queries to compile statistics about the information in dblp. For example, the query below shows the most frequent (known) countries of birth of creators listed in dblp. Note that the validity of these statistics may be heavily skewed and depends on the availability of biographical data in Wikidata as well as the existence of an interlinkage between dblp and Wikidata. Currently, both are still assumed to be quite incomplete.

```sparql
PREFIX datacite: <http://purl.org/spar/datacite/>
PREFIX litre: <http://purl.org/spar/literal/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
SELECT ?country_of_birth (COUNT(DISTINCT ?pers) AS ?count) WHERE {
  ?pers datacite:hasIdentifier ?id .
  ?id datacite:usesIdentifierScheme datacite:dblp .
  ?id litre:hasLiteralValue ?pid .
  SERVICE <https://qlever.dev/api/wikidata> {
    ?pers_q wdt:P2456 ?pid .
    ?pers_q wdt:P19/wdt:P17/rdfs:label ?country_of_birth .
    FILTER (LANG(?country_of_birth) = "en") .
  }
}
GROUP BY ?country_of_birth
ORDER BY DESC(?count)
LIMIT 10
```
[Run this query](https://sparql.dblp.org/?query=PREFIX+datacite%3A+%3Chttp%3A%2F%2Fpurl.org%2Fspar%2Fdatacite%2F%3E%0APREFIX+litre%3A+%3Chttp%3A%2F%2Fpurl.org%2Fspar%2Fliteral%2F%3E%0APREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+wdt%3A+%3Chttp%3A%2F%2Fwww.wikidata.org%2Fprop%2Fdirect%2F%3E%0ASELECT+%3Fcountry_of_birth+%28COUNT%28DISTINCT+%3Fpers%29+AS+%3Fcount%29+WHERE+%7B%0A++%3Fpers+datacite%3AhasIdentifier+%3Fid+.%0A++%3Fid+datacite%3AusesIdentifierScheme+datacite%3Adblp+.%0A++%3Fid+litre%3AhasLiteralValue+%3Fpid+.%0A++SERVICE+%3Chttps%3A%2F%2Fqlever.dev%2Fapi%2Fwikidata%3E+%7B%0A++++%3Fpers_q+wdt%3AP2456+%3Fpid+.%0A++++%3Fpers_q+wdt%3AP19%2Fwdt%3AP17%2Frdfs%3Alabel+%3Fcountry_of_birth+.%0A++++FILTER+%28LANG%28%3Fcountry_of_birth%29+%3D+%22en%22%29+.%0A++%7D%0A%7D%0AGROUP+BY+%3Fcountry_of_birth%0AORDER+BY+DESC%28%3Fcount%29%0ALIMIT+10)

## Further reading

* https://dblp.org/rdf/docu/
* https://www.w3.org/2009/sparql/wiki/Main_Page
* https://kgbook.org/