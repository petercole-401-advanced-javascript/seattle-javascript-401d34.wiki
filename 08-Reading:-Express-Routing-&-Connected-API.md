[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 08 Reading: Express Routing & Connected API

### Routing

- Routes can be managed in separate modules from the main server
- This allows for a cleaner, more semantic and organized main server

- The revamped server will look something like this:
  - index.js - Entry Point
  - server.js - Hub, Exported Server
  - models/categories.js, etc - Data Models
  - routes/categories.js, etc - Routers and Handlers

### Extra Reading

https://expressjs.com/en/guide/routing.html

https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4