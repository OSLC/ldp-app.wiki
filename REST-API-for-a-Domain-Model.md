
Defines a simple algorithm for creating an HTTP REST API for any domain model leveraging LDP.

**1 Start by determining what domain model entities need to be gettable resources**

Generally every class in the domain model is a gettable candidate, but not all classes need to be directly accessible. Sometimes simple related classes can be treaded as "local" resources. Structured data classes (UML DataType) like Address are a good example. These local resource generally don't have any outgoing links to other resources and don't need to be directly accessible.


![Example Domain Model](https://github.com/OSLC/ldp-app/blob/master/example/University%20Example.tiff)

Each gettable resource is a SPQRQL graph.

The Gettable resources (with examples) will be:

-   University ---> http://localhost:3030/univ/umaine
-   Student ---> Address - http://localhost:3030/univ/umaine/students/727175
-   Professor ---> http://localhost:3030/univ/umaine/teachers/P154567
-   Course ---> http://localhost:3030/univ/umaine/courses/CS101

Address is not a gettable resource, rather it is a DataType that represents a local resource that is included with the related gettable resource.

**2 Determine the URIs for the gettable resources**

The URI for each resource must be an identifier that does not change. 

-   University: university id, an assigned text string like umaine
-   Student: a numeric student id like 727175
-   Teacher: a mnemonic professor id like P154567
-   Course: a mnemonic course id like CS101 indicating the subject area, level and id

**3 Create LDPCs for each multi-valued association to another gettable resource**

The LDPCs are used to get, add and remove members of the multi-valued association to a gettable resource. LDP provides a consistent REST API that can be used for any containment association.

In simple cases where the domain class has only one containment association, and ldp:contains is a suitable name for the property, the its probably OK to use an LDP BasicContainer.

But generally a domain class will have more than one containment association, and the domain model will want to use domain-specific names for the properties. In this case, the REST API for managing the containment associations can be separated from the domain model itself using LDP DirectContainers:

-   membershipResource - specifies the containing domain class
-   hasMemberRelation - specifies the domain property that actually asserts the members.

REST POST, GET, PUT and DELETE operations on the LDPC provide a standard means of dealing with any containment associations in the domain model, eliminating the need to define these REST calls on each domain model containment association.

Operations on the LDPCs can be implemented indirectly using actual assertions in the domain model itself. This avoids storing any redundant assertions in the data source.

The URI path of the LDPC is the of the URI of the membership container followed by / and the name of the multi-valued association.

Each LDPC will be a DirectContainer with:

-   ldp:membershipResource is the class containing the multi-valued property - http://localhost:3030/univ/umaine
-   ldp:hasMembrerRelation is the URI of the multi-valued association: <http://university.org/ns/edu#students> with the corresponding LDPC <http://localhost:3030/uuniv/umaine/students>, the URL to the DirectContainer for University.students.