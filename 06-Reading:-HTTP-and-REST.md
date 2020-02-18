[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 06 Reading: HTTP and REST
([source](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-06/DISCUSSION.html))

## HTTP
- The Hypertext Transfer Protocol (HTTP) is a stateless application-
   level protocol for distributed, collaborative, hypertext information
   systems. It uses:
  - Request methods
  - Request header fields
  - Response status codes
  - Response header fields
  - The payload of messages (metadata and body content)
  - Mechanisms for content negotiation ([source](https://tools.ietf.org/html/rfc7231))

#### HTTP/1.1 request
- A HTTP/1.1 request is formatted in text and transferred using TCP
  - The first line of the request contains the METHOD, URL, and HTTP VERSION
  - The following lines are the request HEADERS
    - Each header is separated by a newline character
    - A header is a key value pair separated using a colon
    - Headers containing more than one value separate each value using a semicolon
    - The header section of the request is terminated with an empty line
  - An optional body follows the header section

- Safe methods should only be used for information retrieval and should not change the server state
- __Idempotent__: methods where if two identical requests are made they should get an identical response
- __Cacheable__: the client should be able to cache the response

#### HTTP/1.1 response
- A HTTP/1.1 response is formatted in text and transferred using TCP, like the request
- The first line of the response contains the HTTP VERSION, STATUS CODE, and STATUS MESSAGE
- The following lines are the request headers and are formatted exactly the same way as the request headers
- The header section of the request is __terminated with an empty line__
- An optional body follows the header section

## REST
- REST, or __REpresentational State Transfer__, is a means by which we can reference, manipulate, and transfer state
- Using HTTP as the transfer protocol, uses a common set of __methods__ (called “verbs”) to operate on the __state__ of a resource (“noun”)
- A __RESTful Endpoint__ is a URI allows you to performing CRUD operations over HTTP
- For Example: http://api.server.com/api/v1/people
  - http:// - Protocol/Scheme
  - api.server.com - Domain or Server
  - /api/v1 - API Endpoint
  - /people - The resource (This identifies a collection: all people)
  - /people/12345 - A more specific resource: The person with id 12345

## Swagger
- The standard for documenting REST APIs is with a “live” documentation system: Open API (formerly “Swagger”)
- Once generated, Swagger Docs present developers a way not only see how to use an API, but to actually use it
- This is documentation that allows for live requests from within it
