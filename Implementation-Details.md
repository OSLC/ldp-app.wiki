Documents the overall architecture of LDP.js by following a GET operation from start to finish.

LDPjs is a Node.js web application for handling LDP requests and displaying them using a simple graph. Key components:

-   app.js - the web application
-   service.js - implements the LDP REST services
-   db.js - implements the RDF data source on MongoDB
-   media.js - defines the two supported media types: text/turtle and application/json+ld
-   turtle.js - implements the turtle serializer
-   jsonld.js - implements the JSON-LD serializer
-   viz.js - implements the graph visualizer

Most of the rest of these notes cover details in service.js.

## app.js

Creates the express app, sets the routes, initializes the database, and sets up the graph visualization service.

Uses config.json to specify the configuration information:
{
	"scheme": "http",
	"host": "localhost",
	"port": 3000,
	"context": "/univ",
	"storageImpl": "ldp-service-jena",
	"jenaURL": "http://localhost:3030/univ/"
}

env configuration properties:
* scheme - http or https
* host - the host name
* port - the http port
* context - the root URI pathname for LDP resources serviced by this configuration. Other context roots could use a different storageImpl.
* storageImpl - the concrete implementation of the storage.js services to use
* jenaURL - for ldp-storage-jena, the URL of the Fuseki TDB dataset that provides the graph database to use. ./fuseki-server --config=../config-univ.ttl starts the Fuseki server using the dataset in the config-univ.ttl file. 


App env configuration properties, there's a lot of stuff there to support Bluemix environment configuration.
* listenHost - host for this app: environment or config.host
* listenPort - port for this app: environment or config.port
* scheme - for appBase and ldpBase
* host
* port
* context - LDP root URI pathname
* appBase - config scheme://host:port
* ldpBase - config scheme://host:port/context - used only to initialize the root container in the example MongoDB database if it doesn't already exist. Simply creates an LDP BasicContainer at the ldpBase URL. This assumes the database has to have a root container, which could have been created by a PUT to an empty repository, or from OSLC discovery information used to initialize a ServiceProviderCatalog as a BasicContainer.

ldpBase should be a BasicContainer in the database that is the root of the containment hierarchy for a particular data source. If this resource doesn't exist in the data source, it should be created, perhaps as part of storage.initi(env, callback)

Sets the following routes:
1. express.static(__dirname + '/public') to serve static HTML pages from ./public folder
2. moved to ldp-service: route to fill in req.fullURL = env.appBase + req.originalUrl. appBase is the scheme//host:port from the env/config information.
3. moved to ldp-sdervice: Route to fill in req.rawBody which is used in the jsonld and turtle parser, and in the LDP service PUT and POST methods to read the entity request body.
4. Initializes the db storage services, if there were no errors:
    1. initializes the app.use(ldpService(env)) - 
        * moved to db.init(): attempts to db.get the root container and attempts to create it if it doesn't exist
        * sets app.route(env.context + '*') , env.context is the ldpBase URL path name. Meaning the req.originalUrl is what matched this pathname, not the fullURL
        * provides all the route.http methods (route.get(function(req, res, next), etc.) these all end in req.end(), and never call the route next() function.
    2. initializes the vis services(app, env) - In the sample app index.html resource, every HTTP operation calls a refresh() function that calls visualize which does a GET on /v to get the JSON representation for d3 and redraws the graph, and gets the resource to update its content. 
        * adds a route: app.get('/v', function(req, res, next) {
        * uses the db storage service to read all the triples, converts them into a JSON representation that can be consumed by http://d3js.org/d3.v3.min.js 
    3. the LDP and VIS services are on different routes (typically /r and /v) so only one of them will ever actually return anything. It is the index.html file that calls both of them to refresh its page.
5. route to handle errors - writes an error to the console, and does res.send(500, 'Something broke!');

## GET: function get(req, res, includeBody)

includeBody is a boolean to determine if the body should be returned - resource.head calls get(req, res, false), resource.get calls get(req, res, true) to share the common code. The problem is that head still causes the resource to be read and serialized, even though it isn't sent. This is inefficient, but may be necessary in order calculate the common headers and set the proper link headers for LDP containment..

delegates the GET to the db.get(url, function(err, document))

examines err to set status codes appropriately, does res.sendStatus() and returns if it can't continue.

examines the request accept header to determine what serializer to use. Note the db may use its own request and accept header to interact with the underlying database, but that is database implementation specific and should not be exposed at this level

### adds common headers (GET, POST, OPTIONS):

-   sets Allow header to GET, HEAD, DELETE, OPTIONS
-   if the document is a container, 

-   sets response links type to the document interaction model
-   adds POST to the allow header
-   sets Accept-Post allowed media types (turtle, jsonld, json)

-   if it not a container,

-   adds PUT to the allow header

### Inserts some calculated triples that aren't stored in the document: insertCalculatedTriples()

-   based on preferences, determines how members of a container should be handled. This information is not necessarily stored in the resource, and the membership could be returned in multiple ways based on request preferences in the Prefer header.
-   handles the LDP container membership predicates for ldp:contains, or the LDP membership predicate

Questions:

-   what can be done with the Prefer heard regarding the containment triples and their representation?

Prefer return=representation preference

Client provides a hint to help the server form an appropriate response from potentially large containers.

Server uses the Preferences-Applied header to indicate what it did.

Representation can be include or omit, and currently the URLs provided only apply to LDPCs

Prefer: return=representation; include="http://www.w3.org/ns/ldp#PreferMinimalContainer"

**http://www.w3.org/ns/ldp#PreferContainment**
returns: 
- LDPC URI, ldp:contains , resource-URI

**http://www.w3.org/ns/ldp#PreferMembership**
returns: 
- membership-constant-URI membership-predicate  member-derived-URI
- member-derived-URI membership-predicate  membership-constant-URI

**http://www.w3.org/ns/ldp#PreferMinimalContainer**
Returns only information about the container, its memberrship resource and relation.

membership and containment triples are the same for BasicContainers.

-   where are the containment triples stored for a DirectContainer - in the domain specific properties, the DirectContainer ldp:members, or both?

The MongoDB implementation only stores the domain specific triples. Each resource has a membershipResourceFor property that references its container. Each resource has a containedBy property referencing its container. GET on the container resource does a query for a container's resources and mixes in containment triples.

-   What triples are dynamically calculated and how?

There are two sets of triples added: 

1.  the membership triples defined for the LDPC potentially customized by the Prefer header
2.  the containment and/or membership information about the LDPC, depending on the Prefer header

[LDP Best Practices and guidelines](https://www.w3.org/TR/ldp-bp/)

What should be stored depends on what users are more likely to GET. This is probably the domain specific vocabulary, not LDP.

serializes the document (document is MongoDB specific) based on the content type. uses jsonld.js or turtle.js serializers for this.

handles Preference-Applied header

generates an eTag and writes the ETag and Content-Type headers.

if includeBody is true, does res.end(newBuffer(content), 'utf-8') to send the response body. otherwise just does res.end.

## insertCalculatedTriples

## PUT:

parses the request based on the Content-Type, returns 400 if there's a parse error

attempts to GET the resource

-   returns 500 if the GET fails
-   returns 410 if the document exists, but was deleted
-   calls putUpdate on an existing document
-   calls putCreate to put a new document

## putUpdate: updates an existing resource

Not allowed on container, only on LDP-RS. 

checks the the If-Match header and returns 428 if its missing

insertCalculatedTriples

serializes the resource

calculates the eTag and returns 412 if it doesn't match

removeMembrership() - removes containment triples from the request body

updates the interaction model

removes the membership triples for a membership resource so they are not stored directly

calls db.put to write the document to the database

## putCreate: creates a new resource which can be a basic or direct container

can be used to create new basic or direct containers

does not put the new resource in any container that might be in its path. Use POST instead.

creates a new document

updates its interaction model from the triples- but doesn't override an existing interaction model

-   look at the triples in the document to see if its a LDP-RS, BasicContainer or DirectContainer
-   if not, interactionModel is ldp.RDFSource
-   if its a DirectContainer, get its membership pattern

-   membershipResource
-   hsMemberRelation and/or isMemberOfRelation

-   creates the membership resource if the PUT is creating a new DirectContainer and the membership resource isn't the DirectContainer itself

## POST:

Add a new resource to a container, resource can be LDP-RS, BasicContainer, or DirectContainer.

calls db.findContainer to get the container for the URL

returns 405 if its not a container

assigns the URI from the Slug header if any

-   calls db.reserveURL to try to reserve the URI using the Slug
-   uses uniqueURI if there's no slug, or the URI with the Slug can't be reserved

the URI using the Slug will fail to be reserved if its already been used, but was subsequently deleted (410). This prevents URI from being reused.

db.releaseURI could be used to allow the URI to be reused. But service.js only uses this to release URIs it reserved, but couldn't use because of some other error on the PUT or POST.

Clean them up using Robo 3T to directly edit the MongoDB graphs.