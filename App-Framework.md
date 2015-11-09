## How it works

The FlareTail.js app library is a MVC Web app framework *under development*, purely based on ECMAScript 2015 and Service Workers. It learns the structure from other popular frameworks like CakePHP and Backbone.js.

## Router

```js
// Activate the router
BzDeck.router = new FlareTail.app.Router(BzDeck);
// Find a route from the current URL
BzDeck.router.locate();
// Navigate to other URL
BzDeck.router.navigate('/home/requests')
```

## Events

Events can be used everywhere to communicate within MVC.

```js
// In a controller
this.on('V:SearchRequested', data => this.exec_search(data.params));
// in a view
this.trigger(':SearchRequested', { params });
```

## DataSource

Currently only [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) is implemented as the database back-end. [Web Storage](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) could be added here.

## Model

Models should not directly access DOM or `location`. Each model item is usually retrieved via a Collection.

## Collection

A collection of models. The `set`, `get`, `get_some`, `get_all`, `has` and `delete` methods are available.

## View

Front-end implementations. The `get_fragment`, `get_template` and `fill` methods as well as `widgets` are available. Views should not directly access `location` or navigate to other URLs; that should be done by the corresponding controller.

## Helper

Small, reusable UI parts used in views.

## Controller

Controllers should not directly access DOM.
