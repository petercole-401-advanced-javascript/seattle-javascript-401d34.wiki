[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 09 Reading: API Server
([source](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-09/DISCUSSION.html))

## Express: Router Parameters

- Parameters can be read
```javascript
app.get('/places/:city', (req, res) => {
  // req.params.city is now a readable value
})
```

- Middleware can add things to the request object
```javascript
app.get('/places/:city', getZip, (req, res) => {
  // req.params.city is read from the param
  // req.body.zip was grafted onto the request object by the getZip middleware
})
```

- Use middleware on every request
```javascript
app.use(getZip)
```

- Examples of Middleware rules from reading that I find useful
```javascript
router.param('city', function (req, res, next, id) {
  console.log('Only runs on routes that have a city param')
  next()
})

## Mongoose Sub Docs

- Mongoose is a schema driven object-relational mapping tool to help structure our MongoDB
- MongoDB are unstructured to start
- Enter Mongoose: gives a level of rules and validation to put around our data models
```javascript
// That middleware will not run here
router.get('/places/seattle', function (req, res, next) {
  res.send(`Zip: ${req.body.zip}`);
})

// That middleware does run here
router.get('/places/:city', function (req, res, next) {
  res.send(`Zip: ${req.body.zip}`);
})

// But not here
router.get('/flights/to/:airport', function (req, res, next) {
  res.send(`Zip: ${req.body.zip}`);
})
```
- Mongoose lets us use schemas on the data 'structures' within the data, like a car company having vehicle classes, different models within, different stats and components on each of those cars that bear repetition
- If the data is seen often, the schemas can be reused too

## Joining in Mongoose

- populate() is a method we can use in Mongoose to connect 2 collections
    - Method 1: physically joining using a reference to another collection
    - Method 2: Virtual Population
      - Create a virtual field in a document pointed to a field in another one.
      - In pre('find') you do a collection “on the fly” which can be more efficient than storing the relation.

- __Direct joins__ use an array, pushing, and finding methods. Quick to use the find method, but takes more management with CRUD methods

- Whereas __Virtual joins__ require making a new field in the constant and connecting them with named fields. It's slow, but convenient.