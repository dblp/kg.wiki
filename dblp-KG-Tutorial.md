# dblp KG Tutorial

<img src="dblp-kg-sketch.png" width="557px" />

In this tutorial we aim to give dblp KG beginners a **guided tour** to explore what kind of data can be found in the knowledge graph. We strongly encourage you to run the examples given below, tweak them to your liking on our live query server, and try to come up with your own queries. We are convinced that the best way to learn SPARQL queries is to dive right in and play around with it.

Be bold: Even if your query is too demanding for our server to compute a result, you can't really break anything.

## SPARQL Basics

```sparql
SELECT * WHERE {
  ?subject ?predicate ?object .
}
LIMIT 100
```
[Run this query](https://sparql.dblp.org/?query=SELECT+%2A+WHERE+%7B%0A++%3Fsubject+%3Fpredicate+%3Fobject+.%0A%7D%0ALIMIT+100&exec=true)

```sparql
SELECT * WHERE {
  ?subject ?predicate ?object .
}
```
[Run this query](https://sparql.dblp.org/?query=SELECT+%2A+WHERE+%7B%0A++%3Fsubject+%3Fpredicate+%3Fobject+.%0A%7D&exec=true)


## Publications and Creators

The core of the dblp KG models the authorship relation between publications and creators. 

```sparql

```

[Run this query](https://sparql.dblp.org/?query=+&exec=true)