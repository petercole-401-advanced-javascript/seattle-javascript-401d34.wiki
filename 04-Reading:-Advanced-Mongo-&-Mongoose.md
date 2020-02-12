[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 04 Reading: Advanced Mongo & Mongoose

## Testing Mongo ([source](https://dev.to/paulasantamaria/testing-node-js-mongoose-with-an-in-memory-database-32np))

- __Repository Pattern__ A Repository mediates between the domain and data mapping layers, acting like an in-memory domain object collection. Client objects construct query specifications declaratively and submit them to Repository for satisfaction. Objects can be added to and removed from the Repository, as they can from a simple collection of objects, and the mapping code encapsulated by the Repository will carry out the appropriate operations behind the scenes.
![repository pattern example](https://cubettech.com/wp-content/uploads/2015/07/Reposiory-Design-Pattern.png "repository pattern example")

## Interfaces and Repositories ([source](https://cubettech.com/resources/blog/introduction-to-repository-design-pattern/))

## Additional Resources

### supergoose ([source](https://www.npmjs.com/package/@code-fellows/supergoose))
 - Combines SuperTest and Mongoose Memory Server to reduce (hopefully) the pain of testing a Mongoose API ([source](https://github.com/jetcitysoftware/supergoose/blob/master/supergoose.js))

### mongodb-memory-server ([source](https://www.npmjs.com/package/mongodb-memory-server))
- Spinning up mongod in memory for fast tests. If you run tests in parallel this lib helps to spin up dedicated mongodb servers for every test file in MacOS, *nix, Windows or CI environments (in most cases with zero-config).

