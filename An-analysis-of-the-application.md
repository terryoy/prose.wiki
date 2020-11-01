
## Router

First to look at is the route mappings for the front end application(`app/router.js`):

* `/`(default): start()
  * 
* `about(/)`: about()
* `chooselanguage(/)`: chooseLanguage()
* `:user(/)`: profile()
* `:user/:repo(/)`: repo()
* `:user/:repo/*path(/)`: path()


## Views

* **AppView**, the first rendered view.
  * **LoaderView** (`views/loader.js`)
  * **SidebarView** (`views/sidebar.js`)
  * **NavView** (`views/nav.js`)
* 


## Configuration

There are some [site configuration](https://github.com/prose/prose/wiki/Prose-Configuration) supported in the original Prose version. I think it is a good place for extra plugin configurations.
