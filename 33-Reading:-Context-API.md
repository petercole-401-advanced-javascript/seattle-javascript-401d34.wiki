[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 33 Reading: Context API ([src](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-33/DISCUSSION.html))

## Context
- Context passes a state down the component tree through a Provider/Consumer relationship, like prop drilling
- A “provider” can make it’s state available, methods can alter it
- At the lower levels any component can “opt-in” and become a “consumer” and receive this.state from context
- Method 1
  - Wrap your component with, and use a function to “get” the context object itself, which is this.state from the provider component
  - Statically declare a connection to the context provider and then use this.context to connect to state from the context provider
- Method 2
  - In a functional component, you can use the useContext() hook to tap right in
  - Returns and provides access to whatever your context provider exports

## Additional Reading
- [context api](https://reactjs.org/docs/context.html)
- [Snackbars in React: An Exercise in Hooks and Context](https://reactjs.org/docs/context.html)
