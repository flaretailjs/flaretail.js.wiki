The FlareTail.js app library is a multithreaded MVC Web app framework *under development*, purely based on ECMAScript 2015 and Service Workers. It learns the structure from other popular frameworks like CakePHP and Backbone.js.

# Main & Worker

## Events

Events can be used everywhere to establish inter-thread communications among MVC + Service.

```js
// In a controller
this.on('V:SearchRequested', data => this.exec_search(data.params));
// in a view
this.trigger(':SearchRequested', { params });
```

# Main thread

## Router

```js
// Activate the router
BzDeck.router = new FlareTail.app.Router(BzDeck);
// Find a route from the current URL
BzDeck.router.locate();
// Navigate to other URL
BzDeck.router.navigate('/home/requests')
```

## Views

Front-end implementations. The `get_fragment`, `get_template` and `fill` methods as well as `widgets` are available. Views should not directly access `location` or navigate to other URLs; that should be done by the corresponding Controller.

## Helpers

Small, reusable UI parts used in views.

## Controller

Controllers should not directly access DOM.

## WorkerProxy

This typically offers the frontend catch-all mechanism for backend Collections, forwarding all method calls from the main thread to the service worker and receiving the results from the worker. This allows Controllers to seamlessly access Collections.

# Worker thread

## DataSources

Currently only [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) is implemented as the database back-end. [Web Storage](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) could be added here.

## Models

Models should not directly access DOM or `location`. Each model item is usually retrieved via a Collection.

## Collections

A collection of models. The `set`, `get`, `get_some`, `get_all`, `has` and `delete` methods are available.

## Handlers

Background services run on a shared worker. Handle bootstrapping, periodic, and other general tasks.
