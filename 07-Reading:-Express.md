[Home](https://www.youtube.com/watch?v=9HOem0amlyg)

# 07 Reading: Express
([source](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-07/DISCUSSION.html))

## Express Routing
- `app.get('/thing', (req,res) => {})`
- 'When a get event happens in our server, on “/thing”, run this function…’

- #### Request Object
  - The `req` part of the sample, it takes `/:parameters`
  - For example, `app.get('/api/:thing',...) = req.params.thing`
  - It also will take Query Strings
  - For example, `http://server/route?ball=round = req.query.ball`

- #### Response Object
  - The `res` part of the sample, it sends data back to the browser/client
  - `send()` and `status()` are methods used by the response to format the output back to the client properly
  - Sends headers with cookies and statues (check out [http.cat](https://http.cat/))

## Express Middleware
- The request can go through a series of functions
- Each has `request`, `response` and `next`
  - This is great for error messages, bringing in other routes, applies defaults, JSON, body and form parsing
  - Checking for log in, your IP, and have we seen you here before
  - Logging logging logging, data and exploration for understanding

## Modularization & Separation of Concerns
- Modularizing your code into logical chunks, usually around detachable functions and classes
- Single Responsibility Principle
- DOES IT MAKE SENSE

## CRUD Operations with REST and Express
- CREATE `app.post('/resource')`
- READ `app.get('/resource')`
- UPDATE `app.put('/resource/:id')`
- DESTROY `app.get('/resource/:id')`

## Server Testing
- Don't run in it
- Export it as a Module
- Then, use supertest to run tests. This isolates issues and saves you from spinning up your server

- This one is straight from the Reading b/c I don't want to blow it
> You can wrap `superagent` in a module (the demo code created an agent.js module that does this). Doing this allows you set up a “mock” of this new agent module. Create a folder called __mocks__ where the agent.js file is with an agent.js file in it. When you invoke jest.mock() on the agent file in your test, jest is smart enough to use the mocked version instead of the real one. From this, we can 100% fake every call to the API. Again – you don’t want your tests of the web server to be dependent on the API running, so mock (fake) it. That way, you are testing only the interface to the API, not the actual data. Remember, you test the data/veracity of the API when you write your API tests, not web server tests.

## Test Pyramid
- Tag all of these for killer tests. Does it touch 100% of your code?
- Units: Server Internal Functions
  - Mock any integrations (like data fetching)
- Integration: How it connects to other services
  - Really connect to other services (hard dependencies)
- Acceptance
  - The server might be a dependency of some other test


### Video for Express Middleware: [source](https://www.youtube.com/watch?v=9HOem0amlyg)