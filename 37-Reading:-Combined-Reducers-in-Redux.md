[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 37 Reading: Combined Reducers in Redux ([src](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-37/DISCUSSION.html))

## Description
- Combined reducers is nothing more than pulling in more than one reducer from source and creating a keyed object from them
- For example,
```javascript
import todoReducer from './todo.store.js';
import itemReducer from './item.store.js';

let reducers = combineReducers({
  todo: todoReducer,
  item: itemReducer,
});
```
```javascript
import * as actions from "../../store/todo.store.js";
import * as itemActions from "../../store/item.store.js";

const mapStateToProps = state => ({
  todo: state.todo,
  item: state.item,
});

const mapDispatchToProps = (dispatch, getState) => ({
  deleteItem: id => dispatch(actions.deleteItem(id)),
  hideDetails: id => dispatch(itemActions.hideDetails()),
});
```