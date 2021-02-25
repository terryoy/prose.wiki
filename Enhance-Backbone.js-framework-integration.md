The old backbone rendering way is MVC with DOM operations, but now we shall try to use more modern frontend framework like React. There are solutions to do this and here we study the current use of Backbone.js and design the new integration method.

## Backbone Study

### Overview

In Backbon.js, there are some major components, which have some default attributes for binding logics.

* **Views**, for rendering views. Attributes are:
  * `el`, automatically lookup the element for render()
  * `template`, rendering content template string, use `_.template()` to render from **underscore** library
    * [template language](http://underscorejs.org/#template)
  * `initialize()`, will be execute in constructor method to do customize initialization
  * `render()`, rendering content into DOM element
* **Events**
* **Models**
* **Collections**
* **Routers**


### Rendering Life Cycle



## Backbone.js alternative solutions

### Backbone.js + MobX + React

[Using backbonejs with MobX](https://itnext.io/using-backbonejs-successfully-with-react-using-mobx-666eceb079f6)
[Migrating from Backbone.js to React.js without losing it](https://medium.com/preply-engineering/migrating-from-backbone-js-to-react-js-without-losing-it-a8b383a102fe)

