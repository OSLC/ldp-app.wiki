# University Example GSP

This example provides content to explore implementing the ldp-service abstract storage service (storage.js) using Graph Storage Protocol introduced in SPARQL Update.

This is a simple example of a University domain <http://university.org/ns/edu#> that manages students, professors and the courses they take and teach respectively. The content for the example is in the example folder.

We consider the university itself, each student, professor and course as GET-able  HTTP resources. So they are both:

-   SPARQL graphs
-   LDP-RS

Each of these resources can be captured in a separate .ttl file where the graph/resource URL and the subject URL just happen to be the same (and therefore a relative URL can be used). Other resource could be included in the graph, and would play roles similar to local references, things that are accessed through the resource, but don't have directly GET-table graph/resource URLs of their own.

Note: subject URIs are URIs, they are not "scoped" by the containing graph or LDPC. So a URI in different graphs would be considered the same subject. Graphs are just named organizations of these things to define HTTP resources and scope queries.

Schema sketch: **Visual Paradigm.app**

![Example Domain Model](https://github.com/OSLC/ldp-app/blob/master/example/University%20Example.tiff)

University

-   name
-   description
-   courses : Course
-   teachers : Professor
-   students : Student

Course:

-   name
-   description
-   credits

Student:

-   name
-   age
-   gpa
-   address: Address (a DataType)
-   takes : Course

Professor

-   name
-   salary
-   teaches : Course

The URI for each resource must be an identifier that does not change. 

-   University: university id, an assigned text string like umaine
-   Student: a numeric student id like 727175
-   Teacher: a mnemonic professor id like P154567
-   Course: a mnemonic course id like CS101 indicating the subject area, level and id

The **Gettable resources** (with examples) will be:

-   University ---> http://localhost:3000/univ/umaine
-   Student ---> Address - http://localhost:3000/univ/umaine/students/727175
-   Professor ---> http://localhost:3000/univ/umaine/teachers/P154567
-   Course ---> http://localhost:3000/univ/umaine/courses/CS101

## Designing the repository content for LDP using Fuseki/SPARQL Update

The university, student, course, etc. resources are the same - each graph contains only the triples listed.

If the university includes triples for students, teachers and courses, these assertions are also included in the graph for the university. That is, the actual triples for DirectContainers are asserted using the membershipResource-URI hasMembreRelation memberResource-URI, they are not asserted in the LDPC themselves. Rather the LDPCs are used to create a REST API for creating news members of these relationships, adding members, getting members (using generic container methods), and removing members. This why it isn't necessary to define all these REST functions on each of the domain properties. This simplifies the domain REST API and provides good code reuse for containment associations.

Each DirectContainer is also a graph.

No containment or membership triples are asserted for the DirectContainers.

GET on a DirectContainer does a SPARQL query to get the containment/membership triples (depending on the Prefer header) from the membershipResource and hasMemberRelation properties.

POST on a DirectContainer actually asserts the membershipResourcer-URI hasMembrerRelation memberResource-URI, in the domain model, it does not assert an ldp:contains property.

PUT is not allowed on a DirectContainer

-   Put the sample content into Fuseki:

Configuring a read/write data set called univ at ../univ using TDB for storage

**config-univ.ttl:**
```
@prefix :        <#> .
@prefix fuseki:  <http://jena.apache.org/fuseki#> .
@prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs:    <http://www.w3.org/2000/01/rdf-schema#> .
@prefix tdb:     <http://jena.hpl.hp.com/2008/tdb#> .
@prefix ja:      <http://jena.hpl.hp.com/2005/11/Assembler#> .

[] rdf:type fuseki:Server ;
   fuseki:services (
     <#service_tdb_all>
   ) .

# TDB
[] ja:loadClass "com.hp.hpl.jena.tdb.TDB" .
tdb:DatasetTDB  rdfs:subClassOf  ja:RDFDataset .
tdb:GraphTDB    rdfs:subClassOf  ja:Model .
## Updatable TDB dataset with all services enabled.
<#service_tdb_all> rdf:type fuseki:Service ;
    rdfs:label                      "Sample University data set (RW)" ;
    fuseki:name                     "univ" ;
    fuseki:serviceQuery             "query" ;
    fuseki:serviceQuery             "sparql" ;
    fuseki:serviceUpdate            "update" ;
    fuseki:serviceUpload            "upload" ;
    fuseki:serviceReadWriteGraphStore      "data" ;
    # A separate read-only graph store endpoint:
    fuseki:serviceReadGraphStore       "get" ;
    fuseki:dataset           <#tdb_dataset_readwrite> .
<#tdb_dataset_readwrite> rdf:type      tdb:DatasetTDB ;
    tdb:location "../univ"    .
```

This results in these service URIs for Fuseki:

-   http://localhost:3030/*dataset*/query -- the SPARQL query endpoint.
-   http://localhost:3030/*dataset*/sparql -- the SPARQL query endpoint (same as query)
-   http://localhost:3030/*dataset*/update -- the SPARQL Update language endpoint 
-   http://localhost:3030/*dataset*/data -- the SPARQL Graph Store Protocol endpoint for POST, GET, PUT, DELETE
-   http://localhost:3030/*dataset*/upload -- the file upload endpoint.

cd ~/bin/jena-fuseki1-3.8.0
./fuseki-server --config=../config-univ.ttl

Fuseki SPARQL endpoint: <http://localhost:3030/sparql.tpl>

## Creating this example in fuseki univ dataset

See the curl commands in example/umaine-sparql.sh for how to create each of the sample resources.

### Get all the graphs in the univ data set

```
select *
where {graph ?g {}}
```

### Get everything

```
select *
where {graph ?g {?s ?p ?o}}
```

### Get all the information about umaine
```
select *
where {graph <http://localhost:3000/univ/umaine> {?s ?p ?o.}}
```

### Delete umaine  (in order to start over)

`with <http://localhost:3000/univ/umaine> delete {?s ?p ?o} where {?s ?p ?o.}`

### Add umaine to the univ data set

There are multiple ways:

1. Upload a file using <http://localhost:3030/sparql.tpl>

2. use fuseki SPARQL over HTTP (SOH) s-put <data-set-uri> <graph-uri> <source-file>

`~/bin/jena-fuseki1-3.8.0/s-put <http://localhost:3030/univ/data>  [http://localhost:3000/univ/umaine](http://localhost:3030/univ/umaine) ./umaine.ttl`

3. Use SPARQL Update to insert the triples

```
prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix univ:  <http://university.org/ns/edu#>
INSERT DATA {GRAPH students:727175 {
<[http://localhost:3000/univ/umaine/students/727175](http://localhost:3030/univ/umaine/students/727175)>
   rdf:type univ:Student ;
   univ:name "Fred Johnson" ;
   univ:age 33 .
}}
```

4. Use PUT with curl

```
curl --request PUT \
 --url http://localhost:3030/univ/data?graph=http://localhost:3000/univ/umaine \
 --header 'Content-Type: text/turtle' \
 --data-binary @./umaine.ttl \
 --verbose
```

## LDPC DirectContainer Operations

### GET all the umaine students using the students LDPC

This would be a GET on the students LDPC DirectContainer, which is a query on the ldp:hasMemberRelation property of the DirectContainer's ldp:membershipResource resource. The interaction model is DirectContainer in this case.

```
<http://localhost:3000/univ/umaine/students>
  a ldp:DirectContainer;
  ldp:membershipResource <[http://localhost:3000/univ/umaine](http://localhost:3030/univ/umaine)>;
  ldp:hasMemberRelation univ:students .
```

First get the membershipResource and hasMemberRelation from the container, then use those to get the members

```
prefix ldp:  <http://www.w3.org/ns/ldp#>
SELECT ?membershipResource ?hasMemberRelation
WHERE {graph <http://localhost:3000/univ/umaine/students> 
  {<http://localhost:3000/univ/umaine/students> 
    ldp:membershipResource ?membershipResource ;
    ldp:hasMemberRelation ?hasMemberRelation .
  }
}
```
```
---------------------------------------------------------------------------------
| membershipResource                  | hasMemberRelation                       |
=================================================================================
| <http://localhost:3000/univ/umaine> | <http://university.org/ns/edu#students> |
---------------------------------------------------------------------------------
```

```
SELECT ?student
WHERE {GRAPH <http://localhost:3000/univ/umaine> {
  <http://localhost:3000/univ/umaine> <http://university.org/ns/edu#students> ?student.
}}
```

```
------------------------------------------------
| student                                      |
================================================
| <http://localhost:3000/univ/students/727175> |
| <http://localhost:3000/univ/students/727188> |
------------------------------------------------
```

Combining them in a subquery to implement the following GET:

`GET http://localhost:3030/univ/umaine/students`

```
prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix univ:  <http://university.org/ns/edu#>
prefix ldp:  <http://www.w3.org/ns/ldp#>

SELECT ?member
WHERE {GRAPH ?membershipResource {
	{SELECT ?membershipResource ?hasMemberRelation
	WHERE {graph <http://localhost:3000/univ/umaine/students> {
		<http://localhost:3000/univ/umaine/students> 
				ldp:membershipResource ?membershipResource ;
				ldp:hasMemberRelation ?hasMemberRelation .}
		} 
	}
	 ?membershipResource ?hasMemberRelation ?member .}
}
```

```
------------------------------------------------
| member                                       |
================================================
| <http://localhost:3000/univ/students/727175> |
| <http://localhost:3000/univ/students/727188> |
------------------------------------------------
```

The nested select gets the DirectContainer's ldp:membershipResource and ldp:hasMemberRelation property.

These are then used to access the following triples, using the membrershipResource as the graph and subject of the outer query.

` ?membershipResource ?hasMemberRelation ?member`

If the interaction model had been BasicContainer, then the nested query wouldn't be needed since we will store the triples with the BasicContainer.

```
prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix univ:  <http://university.org/ns/edu#>
prefix ldp:  <http://www.w3.org/ns/ldp#>
SELECT ?member
WHERE {GRAPH <http://localhost:3000/univ/umaine/students> {
<http://localhost:3000/univ/umaine/students> ldp:contains ?member .}
}
```

In this case, the membership assertions are on the LDPC, which would need to also be a domain object. This is only useful for simple cases where the domain class is also an ldp:BasicContainer, and only contains one set of members provided using the ldp:contains property. Directories and Files would fit this pattern.