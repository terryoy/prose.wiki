
## Router

First to look at is the route mappings for the front end application(`app/router.js`):

* `/`(default): start(), rendering the `StartView` page.
* `about(/)`: about(), rendering the `DocumentationView` page.
* `chooselanguage(/)`: chooseLanguage(), rendering the `ChooseLanguageView` page.
* `:user(/)`: profile(), rendering the  `ProfileView` page, including the `SearchView` and the `ReposView` components.
* `:user/:repo(/)`: repo(), rendering the `RepoView` page, with exception handling.
* `:user/:repo/*path(/)`: path(), rendering a bunch of functions for editing a repository's content, including:
  * `tree`: repo(), rendering the `RepoView`.
  * `new`, `blob`, `edit`, `preview`: post(), rendering the `FileView` page.
* (included view): error(), rendering the `NotificationView` page.
* (included view): initialize(), rendering the `AppView` page.


## Views

* **AppView**, the first rendered view.
  * **LoaderView** (`views/loader.js`)
  * **SidebarView** (`views/sidebar.js`)
  * **NavView** (`views/nav.js`)
* 


## Configuration

There are some [site configuration](https://github.com/prose/prose/wiki/Prose-Configuration) supported in the original Prose version. I think it is a good place for extra plugin configurations.
