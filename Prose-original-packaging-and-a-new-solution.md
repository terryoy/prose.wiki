There are a few tasks in the original packaging functions in the original Prose scripts. It is not like the webpack way of entry files. Instead, it seems a lot of coupling between the source code and the generated code, as it uses different jobs to generate different content.

There is also some info for building and bundling from the original project's [wiki page](https://github.com/prose/prose/blob/master/CONTRIBUTING.md#building--installing).

## Original packaging

### 1. entry file and building

There are a lot of paths described in `gulpfile.js`, so it's not an instant answer to which should be the entry file.

* vendorScripts
  * `vendor/liquid.js`
* app
  * `app/**/**/*.js`
* templates
  * `templates/**/*.html`
* css
  * 'style/**/*.scss'
* test
  * `test/**/*.{js, json}`,
  * `test/index.html`,
  * `!test/lib/index.js // built test file`

After tracing the build scripts for production build, I found out the build sequence

* `templates`
  * create "dist" folder
  * execute the scripts`build.js`, which does the following things
    * pack all the "templates/**/*.html" files as strings and export as a JS module, bundling to `dist/templates.js`
    * add a default translation(EN) as a JS module, bundling to `dist/en.js`
* `oauth`, use a local "oauth.json" for OAuth settings, or download a default one from the original website.
* `build-app`
  * add **the entry file** "./app/boot.js"
  * bundle to "app.js" *(as a buffer)*
  * add "vendorScripts" with app and bundle into "prose.js", which is the final JS bundle file.
* `css`
  * add css entry file "style/style.scss"
  * bundle into file "prose.css"

### 2. translations

It is kind of an independent job for the translations, as the files are separated copied when it's deployed.

The job script is `translations/update_locales`, which use yaml to generate the final JSON files as the i18n resources.

The problem is, **the source files(e.g. "boot.js", "chooseLanguage.js") are "requiring" the files, so it makes some trouble when I tried to re-organize them.

### Major problem

The major problem I'm not happy with is that the "source code" files are not **obviously** separated from the other files.

Also, the "vendor" scripts are not managed by node modules.

These problems become more intolerable after some years since their last update. 

So I kind of want to improve that, use a more **modern way** to manage the JavaScript modules.

## New Packaging - Parcel.js

Considering the zero config tool - [Parcel.js](https://parceljs.org/), it comes in with a lot of features for the ease of pain:

* `index.html` as an entry. I can simply reuse the original `index.html` as an entry.
* hash string in the file, for CDN caching.
* `babel` transpiler, and resource import handling.

[Done] Parcel packaging replacement.

Code Splitting in Parcel is tricky, because it uses an async API to do so, and it needs to be put in the right place in the current's code, which is written mainly in sync code. 

### TODO: Refactoring Tasks

* [Done] replace "lodash" with "lodash-es"
* [Done] remove "jquery-browserify" as it is already indicated in `parcel`.
* [Done] use build variables(`process.env`) instead of `oauth.json` in "config.js" while building.
* [Done] import "*.html" as text string, using "parcel-plugin-txt"(need to replace file extension with "*.txt")
* [ ] code-splitting with parcel

