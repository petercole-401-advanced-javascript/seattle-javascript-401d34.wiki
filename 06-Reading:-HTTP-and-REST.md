[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 06 Reading: HTTP and REST
([source](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-06/DISCUSSION.html))

### HTTP
([source](https://tools.ietf.org/html/rfc7231))
- The Hypertext Transfer Protocol (HTTP) is a stateless application-
   level protocol for distributed, collaborative, hypertext information
   systems. It uses:
  - Request methods
  - Request header fields
  - Response status codes
  - Response header fields
  - The payload of messages (metadata and body content)
  - Mechanisms for content negotiation

- A HTTP/1.1 request is formatted in text and transferred using TCP. The first line of the request contains the METHOD, URL, and HTTP VERSION. The following lines are the request HEADERS. Each header is separated by a newline character. A header is a key value pair separated using a colon. Headers containing more than one value separate each value using a semicolon. The header section of the request is terminated with an empty line. An optional body follows the header section.

- Safe methods should only be used for information retrieval and should not change the server state. Idempotent methods means if two identical requests are made they should get an identical response. Cacheable means the client should be able to cache the response.

- A HTTP/1.1 response is also formatted in text and transferred using TCP. The first line of the response contains the HTTP VERSION, STATUS CODE, and STATUS MESSAGE. The following lines are the request headers and are formatted exactly the same way as the request headers. The header section of the request is terminated with an empty line. An optional body follows the header section.

### REST
- REST is acronym for REpresentational State Transfer. In layman’s terms, is a means by which we can reference, manipulate, and transfer state. Rest uses a common set of methods (called “verbs”) to operate on the state of a resource (“noun”), generally using HTTP as the transfer protocol.

A “RESTful Endpoint” is a URI that identifies the resource. When addressed with a proper method, you are able to effect state. In normal terms, this means “Performing CRUD operations over HTTP”

RESTful Endpoint: http://api.server.com/api/v1/people

http:// - Protocol/Scheme
api.server.com - Domain or Server
/api/v1 - API Endpoint
/people - The resource (This identifies a collection: all people)
/people/12345 - A more specific resource: The person with id 12345

### Swagger
- The standard for documenting REST APIs is with a “live” documentation system: Open API (formerly “Swagger”)

Once generated, Swagger Docs present developers a way not only see how to use an API, but to actually use it. Yes, this is documentation that allows for live requests from with it.



