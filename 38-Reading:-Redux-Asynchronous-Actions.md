[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 38 Reading: Redux Asynchronous Actions ([src](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-38/DISCUSSION.html))

## Reference [redux-thunk](https://www.npmjs.com/package/redux-thunk) for Production

## Pre Thunk Middleware

- A normal action generator returns a function like this
```javascript
const get = (payload) => {
  return {
    type: 'GET',
    payload: payload
  }
}
```

- Sometimes we need that action to get data from a remote API first so we set it up differently
  - the action dispatched from our React App returns a function
  - not an actual action object
  - Redux expects and requires this
- Notice in this example that the function we ran for the action is curried, and receives dispatch(), which it calls with the payload it got from the server
```javascript
let api = 'https://api.mockable.io/api/v1/stuff';

export const get = () => dispatch => {
  return utils.fetchData(api).then(records => {
    dispatch(getAction(records));
  });
};

const getAction = payload => {
  return {
    type: 'GET',
    payload: payload,
  };
};
```

## Thunk Middleware
- __Thunk__ middleware is used instead which is special to Redux
- it inspects every dispatched action
- then either lets it go through with a normal object
- or processes the function
- then dispatches what the function returns
- For example,
```javascript
export default store => next => action =>
  typeof action === 'function'
    ? action(store.dispatch, store.getState)
    : next(action);
```
- `In Redux, middleware is implemented as a curried function that ultimately evaluates the action and determines whether it’s a function or not. If so, it gets invoked with the store’s dispatch() and getState() methods. Otherwise (a normal action creator), it simply runs your action.`

## Additional Resources
- [blog on redux-thunk](https://alligator.io/redux/redux-thunk/)
- [blog on react suspense](https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8/)
- [redux-thunk on github](https://github.com/reduxjs/redux-thunk)
