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
  - Sends headers with cookies and statues (check out [http.cat](http.cat))



## Express Middleware

## Modularization & Separation of Concerns

## CRUD Operations with REST and Express

## Server Testing

## Test Pyramid

### Video for Express Middleware: [source](https://www.youtube.com/watch?v=9HOem0amlyg)