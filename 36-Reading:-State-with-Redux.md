[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 36 Reading: State with Redux

## Redux
- State
- Reducers
  - strategies to alter state
- Actions 
  - methods that get “dispatched” or “run”, which trigger associated reducers

### The Store
- it identifies the reducers and middleware that need to be made available and used globally
- “reducers” to hold and manage just one part of the larger application state
  - in a climbing rack, separate reducers for glacier setups, alpine racks, and trad
  - in a retailer, separate reducers for products, categories, and carts
- Example: Cart
  - creates an initial “empty” state
  - identifies what to do when a certain action is called
  - reducers always “hear” that an action was dispatched
  - they use whatever “payload” they receive to do their work
