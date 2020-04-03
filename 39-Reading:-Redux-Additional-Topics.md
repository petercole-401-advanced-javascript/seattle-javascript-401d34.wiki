[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 39 Reading: Redux Additional Topics ([src](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-39/DISCUSSION.html))

## Redux Stores
- a lot of boiler plate
- internal file and directory names
- reducer and action styles
- modeling the data within the reducers
- community work being done to create a standard

## Redux Toolkit ([link](https://redux-toolkit.js.org/))
- Introducing this helper, that is definitely a subjectively best case scenario for that happening (see link)
- It helps to build reducers and the action sets so that they cooperate and are easy to pick up
- For example,

```javascript
const postsSlice = createSlice({ name: ‘posts’, initialState: [], reducers: { createPost(state, action) {}, updatePost(state, action) {}, deletePost(state, action) {} } })

// Extract the action creators object and the reducer 
const { actions, reducer } = postsSlice

// Extract and export each action creator by name
export const { createPost, updatePost, deletePost } = actions

// Export the reducer, either as a default or named export
export default reducer

// ————— Sample Use ————–
console.log(createPost({ id: 123, title: ‘Hello World’ })) 
// {type : “posts/createPost”, payload : {id : 123, title : “Hello World”}}

// Notice how createSlice transforms your definition?
console.log(postsSlice)

// { name: ‘posts’, actions : { createPost, updatePost, deletePost, }, reducer }
```

## Additional Resources
- redux store patterns
  - [ducks modular redux](https://github.com/erikras/ducks-modular-redux)
  - [redux toolkit](https://redux-toolkit.js.org/)
- state managers
  - [mobx](https://mobx.js.org/getting-started.html)
  - [hookstate](https://hookstate.js.org/)

