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

## Copy Pasta of a helpful Case Study from [Alligator.io](https://alligator.io/nodejs/event-driven-programming/)

- We access the EventEmitter class through the events module. Once imported we’ll need to create a new object from the class to start using it.
```javascript
const EventEmitter = require('events').EventEmitter;
const myEventEmitter = new EventEmitter;
```
- Now we can get started with Event-Driven Programming in Node. Imagine we’re creating a chat room. We want to alert everyone when a new user joins the chat room. We’ll need an event listener for a userJoined event. First, we’ll write a function that will act as our event listener, then we can use EventEmitters on method to set the listener.
```javascript
const EventEmitter = require('events').EventEmitter;
const chatRoomEvents = new EventEmitter;
```
function userJoined(username){
  // Assuming we already have a function to alert all users.
  alertAllUsers('User ' + username + ' has joined the chat.');
}

// Run the userJoined function when a 'userJoined' event is triggered.
chatRoomEvents.on('userJoined', userJoined);
```
- The next step would be to make sure that our chat room triggers a userJoined event whenever someone logs in so that our event handler is called. EventEmitter has an emit method that we we use to trigger the event. We would want to trigger this event from within a login function inside of our chatroom module.
```javascript
function login(username){
  chatRoomEvents.emit('userJoined', username);
}
```
- We could expand further by creating events for when a user logs out, when a message is sent, when a message is received, or any other event we could possibly need for our chat room to be as dynamic as we want it.

## Extra
- [alligator.io](https://alligator.io/nodejs/event-driven-programming/)
- [node docs](https://nodejs.org/api/events.html)