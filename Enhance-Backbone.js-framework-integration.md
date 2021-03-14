The old backbone rendering way is MVC with DOM operations, but now we shall try to use more modern frontend framework like React. There are solutions to do this and here we study the current use of Backbone.js and design the new integration method.

## Backbone Study

### Overview

In Backbone.js, there are some major components, which have some default attributes for binding logics.

* **Views**, for rendering views. Attributes are:
  * `el`, automatically lookup the element for render()
  * `template`, rendering content template string, 
    * [template language from "underscore" library](http://underscorejs.org/#template)
  * `events`, delegates event to method
  * `attributes`, will be set as HTML DOM element attributes for the view's `el`(accept object or function)
  * `constructor()/initialize()`, view customized initialization
  * `preinitialize()`, initialization logic before `initialize()`
  * `render()`, rendering content into DOM element
  * `remove()`, remove's a view and its `el` from the DOM
* **Models**, interactive data and the logic around it
  * `defaults`, default object key and values
  * getter and setters
    * `get()` and `set()`
  * validations
  * initializations
  * conversions
  * #notes:
    * it's better to use a namespace for the models. 
    ```javascript
      const app = {};
      app.Todo = Backbone.Model.extend({ ... });
    ```
* **Collections**, ordered sets of models
  * fetch model's data from server
  * get/set models in collections
    * `create()`, create a model instance in the collection
    * `pluck()`
  * listen for events when model's data change
  * model's `url` property, being used to save data to server
  * `localStorage`, being used to save data to local storage
  * `fetch()`
* **Events**, can extend/mixed objects and provide a `pub/sub` behavior pattern.
  * `on()`, listen to events from self object
  * `off()`, remove callbacks to an event from self object
  * `once()`, trigger callback once when event from self object is fired
  * `trigger()`, fire an event
  * `listenTo()`, listen to events from __other__ object
  * `stopListening()`, remove callbacks to an event from __other__ object
  * `listenToOnce()`, trigger callback once when event from __other__ object is fired
  * [built-in events](https://backbonejs.org/#Events-catalog)
* **Routers**
  * `routes`, route mapping: pattern to method name
    * [pattern](https://backbonejs.org/#Router-routes)
  * `route()`, manually add a route entry
  * `navigate()`, navigate to another route 
  * practice: route callback triggers Collection's "reset" event or other..

### Other Components




### Rendering Life Cycle



## Backbone.js alternative solutions

### Backbone.js + MobX + React

[Using backbonejs with MobX](https://itnext.io/using-backbonejs-successfully-with-react-using-mobx-666eceb079f6)
[Migrating from Backbone.js to React.js without losing it](https://medium.com/preply-engineering/migrating-from-backbone-js-to-react-js-without-losing-it-a8b383a102fe)

