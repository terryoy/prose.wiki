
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

* **AppView**(`views/app.js`), the first rendered view _after authenticated_.
  * **LoaderView** (`views/loader.js`)
  * **SidebarView** (`views/sidebar.js`)
    * `views/sidebar/branches.js`
    * `views/sidebar/history.js`
    * `views/sidebar/drafts.js`
    * `views/sidebar/orgs.js`
    * `views/sidebar/save.js`
    * `views/sidebar/settings.js`
  * **NavView** (`views/nav.js`)
* **DocumentationView** (`views/documentation.js`)
* **ChooseLanguageView** (`views/chooselanguage.js`)
* **ProfileView** (`views/profile.js`)
  * **HeaderView** (`views/header.js`)
  * **OrgsView** (`views/sidebar/orgs.js`)
* **SearchView** (`views/search.js`)
* **ReposView** (`views/repos.js`)
* **RepoView** (`views/repo.js`)
  * **HeaderView** (`views/header.js`)
  * **FilesView** (`views/files.js`)
  * **SearchView** (`views/search.js`)
* **FileView** (`views/file.js`)
  * **HeaderView** (`views/header.js`)
  * **ToolbarView** （`views/toolbar.js`)
  * **MetadataView** (`views/metadata.js`)
  * **ModalView** (`views/modal.js`)
* **NotificationView** (`views/notification.js`)
* **StartView** (`views/start.js`), 

## Data Layer

### Collections (like DAO)

* **branch**
* **commit**
* **file**
* **folder**
* **org**
* **repo**
* **user**

### Model (data models)

Mainly Github's data models:

* **branch**
* **commit**
* **file**
* **folder**
* **org**
* **repo**
* **user**

## Translations

* **toolbar**, editor toolbar text
* **locales** and lang files for different locales

## Configuration

There are some [site configuration](https://github.com/prose/prose/wiki/Prose-Configuration) supported in the original Prose version. I think it is a good place for extra plugin configurations.
