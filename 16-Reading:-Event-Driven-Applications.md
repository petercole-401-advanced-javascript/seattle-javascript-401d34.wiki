[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 16 Reading: Event Driven Applications

## Event Driven Programming

- Everything in JS is an object, everything is a string
- Most actions in Javascript are event driven
- UI Events, Express Routes, CRUD, Model Lifecycle Hooks, React frontend

## Emitting Events

- Examples of emitting events
  - fs filesystem buffers
  - database create, read, updates, deletes
- Event-Driven Programming makes use of the following concepts
  - An Event Handler is a callback function that will be called when an event is triggered
  - A Main Loop listens for event triggers and calls the associated event handler for that event

- We access the EventEmitter class through the events module. Once imported we’ll need to create a new object from the class to start using it.
```javascript
const EventEmitter = require('events').EventEmitter;
const myEventEmitter = new EventEmitter;
```

## Extra
- [alligator.io](https://alligator.io/nodejs/event-driven-programming/)
- [node docs](https://nodejs.org/api/events.html)