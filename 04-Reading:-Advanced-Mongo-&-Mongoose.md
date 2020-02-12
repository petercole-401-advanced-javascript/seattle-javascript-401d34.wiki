[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 04 Reading: Advanced Mongo & Mongoose

## Testing Mongo ([source](https://dev.to/paulasantamaria/testing-node-js-mongoose-with-an-in-memory-database-32np))

- mongodb-memory-server, found on [GitHub](https://github.com/nodkz/mongodb-memory-server) and [NPM](https://www.npmjs.com/package/mongodb-memory-server) allows us to start a `mongod` process that stores the data in memory
  - Offers much faster development
  - Don't have to create any mocks
  - Reliable and easy testing
  - HOWEVER, eats memory and slower actual test runtimes
  - Boilerplate example ([source](https://github.com/pawap90/test-mongoose-inmemory))

## Interfaces and Repositories ([source](https://cubettech.com/resources/blog/introduction-to-repository-design-pattern/))

- __Repository Pattern__
  - "A repository mediates between the domain and data mapping layers, acting like an in-memory domain object collection. Client objects construct query specifications declaratively and submit them to Repository for satisfaction. Objects can be added to and removed from the Repository, as they can from a simple collection of objects, and the mapping code encapsulated by the Repository will carry out the appropriate operations behind the scenes.
  - Repository pattern separates the data access logic and maps it to the business entities in the business logic. Communication between the data access logic and the business logic  is done through interfaces.
  - To put it simply, Repository pattern is a kind of container where data access logic is stored. It hides the details of data access logic from business logic. In other words, we allow business logic to access the data object without having knowledge of underlying data access architecture.
    - Centralization of the data access logic makes code easier to maintain
    - Business and data access logic can be tested separately
    - Reduces duplication of code
    - A lower chance for making programming errors"

![repository pattern example](https://cubettech.com/wp-content/uploads/2015/07/Reposiory-Design-Pattern.png "repository pattern example")

## Additional Resources

### supergoose ([source](https://www.npmjs.com/package/@code-fellows/supergoose))
 - Combines SuperTest and Mongoose Memory Server to reduce (hopefully) the pain of testing a Mongoose API ([source](https://github.com/jetcitysoftware/supergoose/blob/master/supergoose.js))

### mongodb-memory-server ([source](https://www.npmjs.com/package/mongodb-memory-server))
- "Spinning up mongod in memory for fast tests. If you run tests in parallel this lib helps to spin up dedicated mongodb servers for every test file in MacOS, *nix, Windows or CI environments (in most cases with zero-config)"

